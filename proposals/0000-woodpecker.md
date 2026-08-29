# Separating GHC's CI from the forge (or: woodpecker)

## Abstract

GHC's developer experience has been a disaster for a while, alienating potential contributors and wasting
precious maintainer's time.

In a joint attempt of figuring a way out of this precarious situation, I have
investigated alternative CI systems for GHC and present an upgrade-path away from Gitlab CI to woodpecker CI.

This effort shall also lay the groundwork for a potential move away from GitLab as a forge, although
this topic is out of scope for this proposal.

## Background

GHC has been running on a self-hosted GitLab instance since early 2019:

- https://mail.haskell.org/pipermail/ghc-devs/2018-October/016425.html
- https://www.haskell.org/ghc/blog/20190403-infra-status.html

In the past years significant resources have been invested in its maintenance:

- infrastructure
- GHC developers time (Ben apparently used to do GitLab maintenance in his free time)
- a full time devops paid by the Haskell Foundation, where part of the responsibilities were GitLab maintenance

GHC development is now fully centralized around GitLab. It provides both the forge and the CI.

## Problem Statement

I postulate that GHC GitLab as a forge and a CI system is unreliable, makes contributions harder than necessary
and wastes precious resources.

There's a large trail of evidence on this. I don't want to spend too much time on proving this argument, since
all involved parties should be well aware of it. But for a potentially uninformed
reader, here are some pointers:

- https://gitlab.haskell.org/ghc/ghc/-/work_items/26728
- https://haskell-status.org/xnn0
- https://mailman.haskell.org/archives/list/ghc-devs@haskell.org/thread/AKWY3G76BMMOS6CNV5PZ64PHNWGDK3MM/
- https://mailman.haskell.org/archives/list/ghc-devs@haskell.org/thread/J5EKQI47GTHPFJSOVFR4LLLT3GHZGZ6W/

The nature of these problems have to do with:

- self-hosted forge and CI agents and the required regular maintenance
- GitLab simply being bad software (e.g. insane frontend lag on large PRs)
- LLM bots and load issues

## An incremental way out

After lots of informal discussions with GHC developers, it was my impression that there is some consensus that we need a solution.
However, the exact shape of that solution has not crystallized. E.g. the discussion about moving to GitHub has
shown that there's lots of diverging opinions:

- https://gitlab.haskell.org/ghc/ghc/-/work_items/26824

This is why I propose an incremental way out: instead of doing another full-on migration to another forge, we
invest first into separating the CI from the forge.

This separation has the following benefits:

- isolation and separate scaling (e.g. CI master should run on a different machine)
- more aggressive anti-bot configuration for the CI (there's no value in CI logs being publicly available, that's different for e.g. GitLab issues)
- decoupling

The main point is indeed decoupling. This allows us to migrate only the CI part to a dedicated CI system
that can interact with GitLab and other popular forges, which then gives us the option to potentially migrate
the forge without having to deal with any CI migration. We don't have to solve the forge-discussion right now and we
can make different decisions for these subsystems, which makes them lower risk too.

Further, this also allows us to be incremental about the CI migration itself. We can run another CI system in parallel
and migrate only specific jobs or pipelines.

## A dedicated CI system: Woodpecker

We brainstormed with Magnus and others about possible CI systems. In closer consideration were:

- Jenkins
- CirleCI
- concourse
- buildbot
- woodpecker

The requirements we seek of a CI system are:

- open source
- easy to modify and contribute upstream
- actively maintained
- support for
  - container workflows
  - virtual machine workflows
  - auto-scaling
- ephemeral execution

So in short: we need "reproducible" CI.

Jenkins seemed the most powerful one, but also a pain to maintain and it's not a joy to use in general.
CirleCI isn't actually open source. Concourse seemed to go in a different architectural direction
and seemed hard to hack on. The buildbot architecture is too dated and rigid (pipelines are defined
inside the CI config on the server, not the repo) and the project didn't seem too active anymore.

That's how I arrived at woodpecker.

### Benefits of woodpecker

Woodpecker is simple, has a yaml configuration format and supports most of
our requirements. It appears to be built around "hackability" and KISS and has a certian "unix vibe" to it:

- https://woodpecker-ci.org/docs/development/core-ideas

As such it allows to extend various parts of the CI:

- https://woodpecker-ci.org/docs/administration/configuration/addons
- https://woodpecker-ci.org/docs/administration/configuration/backends/custom
- https://woodpecker-ci.org/docs/usage/extensions/configuration-extension
- https://woodpecker-ci.org/docs/usage/plugins/overview

Further anecdotal evidence on its feasibility include:

1. it's a [fork of the originally popular open source Drone CI](https://woodpecker-ci.org/docs/2.8/about) system after that went proprietary
2. it is supported by codeberg as a [hosted service](https://docs.codeberg.org/ci/#using-codeberg's-instance-of-woodpecker-ci)
3. some major users include [OpenCloud](https://github.com/opencloud-eu/opencloud)

### Differences to GitLab/GitHub CI

Woodpecker CI works a bit different than GitLab/GitHub. It heavily favors docker based workflows and is
as such built around it, although local execution and kubernetes is supported as well.

The execution model is as follows:

- workflows are by default parallelized
- a workflow is a self-contained unit that either succeeds or fails and is triggered by repository events
  - it is executed by a specific backend (docker, kubernetes or local)
  - a workflow contains a series of steps
- steps are by default sequential
  - they share the current working directory
  - a step can execute one or more commands
  - each step runs in a fresh/different environment (e.g. docker container)

So you'd mostly clone the repository just once per workflow.

Steps can form a DAG through the [`depends_on`](https://woodpecker-ci.org/docs/usage/workflow-syntax#depends_on)
feature, which automatically spawns distinct steps in parallel (e.g. step A and B are parallelized if they both depend on step X).
The big caveat here is that they share the same live filesystem of the working directory (for better or worse).

Workflows run in parallel, unless [`depends_on`](https://woodpecker-ci.org/docs/usage/workflow-syntax#depends_on-1) is
used. So unlike steps, dependencies in workflows don't introduce, but break parallelization.

Information passing between steps is limited to the shared filesystem state, since every step runs in its own environment
(e.g. docker container for the docker backend).

Information passing between workflows only works when one workflow triggers another, e.g. via the [Trigger plugin](https://woodpecker-ci.org/plugins/Trigger).
This also means it's possible to trigger workflows in other repositories.

Much of the more high-level functionality is realized through [plugins](https://woodpecker-ci.org/plugins).

### Limitations

The two main limitations for GHC CI that I could identify are:

1. no support for VM workflows
2. no ability to restart only failed workflows

#### Virtualization: Closing the gap with libvirt

A libvirt backend to support VM workflows has been fully implemented by me: https://github.com/woodpecker-ci/woodpecker/pull/6985

Libvirt is a set of tools to create, execute and manage VMs via different hypervisors. It has a rich
ecosystem of cli tools, C APIs and documentation. Building on this ecosystem seemed like a no-brainer
to allow different hypervisors (qemu, bhyve, xen, lxc, vmware, ...). It is possible to automate
the creation of VMs via e.g. cloud-init and `virt-install`.

#### Restarting failed workflows

I've created a WIP branch to add this feature: https://github.com/hasufell/woodpecker/tree/restart-failed

There's probably a fair amount of additional work required to push this over the finish line, but a PoC already works
and it doesn't seem to require major architecture restructuring.

### Caveats and concerns

The plugin infrastructure is built around docker containers that execute elaborate entrypoints. That means given
my libvirt backend above, none of those plugins will work. That means in practice that we will likely have to build
our own set of portable shell scripts to:

- upload artifacts to an object storage (woodpecker server does not store artifacts)
- create releases
- trigger a workflow in another repo

Another thing to notice is that a given woodpecker agent is configured to either be a docker, kubernets, local or libvirt executor
and cannot switch the backend at runtime. So in a VM workflow, we don't have access to a docker executor... all steps will
use the libvirt backend.

An alternative could be to prepare a docker-ready linux VM in which we manually execute those plugins
(since they're merely docker images).

Another alternative might be to use something like [kata containers](https://github.com/kata-containers/kata-containers),
which retrofits VM execution onto the OCI spec, so should work with woodpecker's docker backend. I have not tried it though.

It is possible that there are some more edge cases that aren't yet fully supported by woodpecker. I
do not claim feature parity with GitLab CI. Mapping out all these edge cases does not seem like
a good use of my time. Such migrations can only work well if we focus on the main requirements
(isolation, ephemeral execution) and accept the fact that some things might have to be implemented
differently or that we may have to extend woodpecker at some point.

This indeed poses a small risk, but I believe my libvirt experiment is proof that this is workable.

## GHCup migration attempt

In order to validate my own choices and provide more concrete evidence of the feasibility, I have migrated
GHCup CI to woodpecker, utilizing my experimental libvirt backend: https://codeberg.org/haskell/ghcup-hs/src/branch/master/.woodpecker

I believe this is enough information for the GHC team to make a decision.

## Next steps and funding

The next step will be to simply start migrating some of GHCs pipelines to woodpecker. This will involve:

- setting up a woodpecker instance (the master)
- setting up woodpecker agents on runners
- migrating GHC CI pipelines to the woodpecker configuration

This will give us more insights into the differences of those CI systems and may inform
more work on woodpecker itself or necessary redesigns of GHCs CI.

I estimate that an initial experiment of this may take between 1 and 3 months for a single
senior developer.

My work until now has been sponsored by IOG as part of my engagement in stable-haskell, since the
ability to upstream our patches is important to us.

So the purpose of this proposal is two-fold:

1. gather consensus and make a decision collectively or explore alternatives
2. get the Haskell Foundation (or anyone else) financially involved

If we agree on the technical path forward, then we can discuss the extent and shape of the financial support,
e.g. who exactly would carry out the work, whether there are other possible financial supporters, etc.

So this is as much a tech proposal as it is a pitch for investment and a call for action.

## Stakeholders

* GHC core developers
* GHC contributors
* GHC users
* stable-haskell
* Haskell Foundation

## Success

GHC's CI runs on woodpecker, is well integrated with GitLab and yet isolated from its infrastructure.
Contribution becomes easier, CI more reliable and discussions about migrating to another forge are
now unblocked from the CI discussion.

