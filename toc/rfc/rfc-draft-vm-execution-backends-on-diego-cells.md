# Meta
[meta]: #meta
- Name: VM Execution Backends on Diego Cells
- Start Date: 2026-11-13
- Author(s): @wayneeseguin
- Status: Draft
- RFC Pull Request: (fill in with PR link after you submit it)
- Related RFCs: [GPU umbrella RFC proposal, community#1635](https://github.com/cloudfoundry/community/pull/1635), [rfc-0053-dynamic-disks](https://github.com/cloudfoundry/community/blob/main/toc/rfc/rfc-0053-dynamic-disks.md)
- Affected Component(s): Garden (garden-runc-release and Guardian), Diego (diego-release, including the rep, the executor, and diego-ssh), cf-deployment, volume services (juicefs-release and a BOSH disk broker)

## Summary

Cloud Foundry runs every workload on a Diego cell, and runC is the supported default. This RFC proposes that an operator can also run workloads in virtual machines on Diego cells. The main driver is sandboxed agentic workloads, meaning code that an AI agent or a model wrote and that nobody reviewed. That code needs a boundary stronger than a shared kernel. The backends we built for this are two kinds of microVM, which are small virtual machines that run the app on its own guest kernel, under QEMU or under Firecracker.

The operator sets the backend, and apps do not choose it. The operator can set a backend as the default for the foundation's shared cells, for an isolation segment, or for both. Once the rep setting exists, every app in a segment set to QEMU or Firecracker would run on that backend, and developers would deploy into their spaces as usual. This needs no Cloud Controller change. That setting, which names a cell's default backend, is new work that we have not written, and we have not deployed the segment path end to end.

Garden, the container manager on each cell, has no interface that lets a backend arrive from a separate BOSH release. We compare three shapes for that interface, we lean toward the containerd shim v2 API, and we ask the community to choose. A follow-on RFC, [Per-App Execution Backend Selection and Mixed-Backend Cells](https://gist.github.com/wayneeseguin/0764c9592e58353c96d09f086193c8e8), covers application choice of a backend and several backends on one cell.

## Problem

A runC container shares the host kernel with every other container on the cell. Garden narrows what a container can do with user namespaces, seccomp filters, AppArmor profiles, and capability limits. That has served Cloud Foundry well for code that the platform's tenants wrote and trust. A kernel vulnerability or a gap in a filter is still a path from one container to the host, and from there to every other tenant on the cell. An AI agent runs scripts that a model wrote moments earlier, and some of that code will be hostile, so we want a virtual machine boundary around it.

The next diagram shows where an app's system calls land under runC and under a microVM.

```mermaid
flowchart LR
  subgraph RC["runC container"]
    A1["App process"] -->|"system calls"| HK1["Host kernel"]
  end
  subgraph VM["microVM"]
    A2["App process"] -->|"system calls"| GK["Guest kernel"]
    GK -->|"hypervisor interface"| HV["Hypervisor process"]
    HV --> HK2["Host kernel"]
  end
```

Under runC the calls reach the host kernel directly, so that kernel is the boundary between tenants. Under a microVM they reach a guest kernel, and the host sees only a hypervisor process.

No single backend suits every workload. runC starts fastest and packs the most apps on a cell, so it stays the default. A microVM gives the app a real Linux kernel, and it costs a memory reserve for the hypervisor, a boot time, and a host that exposes `/dev/kvm`, which on many clouds means nested virtualization. An operator therefore wants to offer more than one backend on a foundation and decide which workloads get which one.

The platform does not support that today, for three reasons. Garden can swap the runtime for a whole cell, and a series of changes from SAP contributors, not yet in upstream garden-runc-release `develop` as of our merge base, adds a cell-wide containerd runtime type. That allows one alternate runtime for each cell, and it runs every container under it, including Diego's own helper containers. Next, our proof of concept hardcodes the backend names in Guardian, in the rep and its job template, in the executor, and in a Cloud Controller validator, so a new backend would have to touch all four. Last, no registration path exists for a backend that ships as a separate release. A SAP release that packages an alternate OCI runtime symlinks a shim into `/usr/local/bin` and uses `sed` to edit the garden job's rendered `config.ini`.

One fork that carries every backend does not scale either. In the proof of concept the VM launcher alone is about 26,500 lines of Go, and about 10,700 more net lines sit in the registry, the bundle rules, the containerizer, and the network plugin. We do not want Garden's maintainers to carry that code, and we do not want to carry a fork of it indefinitely.

## Goals and non-goals

We propose these goals.

| Goal | What we mean |
|---|---|
| The operator sets the backend | An operator MUST be able to set the backend as the default for the shared cells, per isolation segment, or both. App developers choose nothing. |
| Choice | An operator MUST be able to offer more than one backend on a foundation, one for each group of cells, and runC MUST remain the default. |
| No change for existing foundations | A foundation that enables no other backend MUST see no change in behavior. |
| Separate releases | Each backend SHOULD ship as its own BOSH release, without edits to another job's files. |
| A small first step | The first phase SHOULD need no change to Cloud Controller, the BBS models, or the cf CLI. |

We do not propose the following.

| Non-goal | What we mean |
|---|---|
| Replacing runC or changing the default | runC stays the default everywhere. |
| A claim that the VM backends are ready for hostile tenants | We treat org managers as trusted, and we call the work a proof of concept. |
| Windows cells, GPU access, or a specific hypervisor | The GPU proposal covers device injection. QEMU and Firecracker are the two we built, and an interface that fits them should fit others. |

## Selection model

An isolation segment dedicates a group of Diego cells to chosen organizations and spaces. The cells advertise a placement tag, which is the segment's name, Cloud Controller puts that tag on every workload of a space assigned to the segment, and the auctioneer considers only cells that carry the tag. Operators already use segments to separate tenants, so we reuse the mechanism and add one setting.

The next diagram follows the choice of backend from the operator's manifest to the backend, and shows that the app developer only targets a space.

```mermaid
flowchart TD
  M["Operator manifest"] -->|"placement tag and backend lists"| CG["Cell group"]
  M -->|"cf isolation segment commands"| SEG["Isolation segment"]
  SEG -->|"assigned to"| SP["Space"]
  DEV["App developer"] -->|"cf push into"| SP
  SP -->|"Cloud Controller adds the placement tag"| AUC["Auctioneer"]
  AUC -->|"places on a cell with that tag"| REP["Rep on the cell group"]
  CG --> REP
  REP -->|"sets the cell default backend"| GD["Garden"]
  GD -->|"checks the allowlist"| BE["QEMU or Firecracker backend"]
```

The operator would deploy a cell group whose garden job lists the backend in `garden.execution_backends`, and whose rep advertises the segment's placement tag and names the cell default backend. The operator would then create the segment, entitle organizations, and assign spaces with the existing commands. A developer would push as usual, the app would land on the segment's cells, and the rep would give its container the segment's backend. Setting the same default on the foundation's shared cells would work the same way, without the segment commands.

The rep MUST apply the default first, to every long-running process and every task that selects nothing, except tasks in a configured staging domain. The policy check MUST run after the default is applied, and the staging exemption MUST work by task domain alone. Garden MUST keep failing closed, so it refuses a backend that is unknown, not on the cell's allowlist, or missing its artifacts, and the container never comes into existence. Garden or the rep MUST refuse a VM-backend container whose process it cannot wrap.

We chose this shape because it needs no API change, because the operator decides and a developer cannot lower the isolation of an app by setting a variable, and because a cell group per backend matches how Windows cells and isolation segment cells are added today.

The model has costs. Each segment needs its own cells, so a foundation that wants three backends needs at least three cell groups. A developer cannot mix backends inside one segment. An org manager can move a space from one segment to another, and we treat org managers as trusted and propose no lock. Buildpack staging runs tenant code under runC today, and the rep's staging exemption only fires when an app selects a backend, which no app does under this model. We propose to exempt the staging domain from the default, which keeps staging on runC, and we list that as an open question.

Two things in this model are not yet shown. The rep setting that names a cell's default backend is not built, and its policy semantics are new. We also did not deploy a segment of VM cells and push an app into it. The proof of concept exercised the VM backends through a per-app selector on mixed cells, which the [follow-on RFC](https://gist.github.com/wayneeseguin/0764c9592e58353c96d09f086193c8e8) covers.

The next diagram shows, step by step, how one app instance would be created on a VM segment once the setting exists.

```mermaid
sequenceDiagram
  participant CC as Cloud Controller
  participant BBS as BBS and auctioneer
  participant Rep as Rep
  participant G as Garden
  participant L as Launcher
  participant H as Hypervisor
  participant Guest as Guest
  CC->>BBS: "Desire the app with the segment placement tag"
  BBS->>Rep: "Place the instance on a cell with that tag"
  Rep->>G: "Create a container with the cell default backend"
  G->>G: "Check the allowlist and the artifacts"
  G->>L: "Wrap the CF launcher with the VM launcher"
  L->>H: "Boot the hypervisor with the guest kernel"
  H->>Guest: "Start the guest"
  Guest->>Guest: "Run the app under Diego's launcher"
  Guest-->>Rep: "Port is healthy"
```

## Provider interface

The VM backends differ from runC in nearly every step of a container's life, and Garden has no seam that carries them. The next diagram shows the contract we propose between Garden and a backend provider, including what crosses between them.

```mermaid
flowchart LR
  subgraph G["Garden"]
    GB["Builds the bundle and owns the cell"]
  end
  subgraph P["Backend provider"]
    DESC["Descriptor"]
    PR["Boots and runs the workload"]
  end
  DESC -->|"registers name, devices, mounts, memory overhead, volume modes"| GB
  GB -->|"create"| PR
  GB -->|"start process"| PR
  GB -->|"stop with grace period"| PR
  GB -->|"attach network"| PR
  PR -->|"metrics and out of memory events"| GB
```

A backend MUST declare a memory overhead that Diego can count, the devices Garden grants, such as `/dev/kvm`, and the volume modes it serves, since Firecracker cannot take a shared directory. It needs a start that waits for Garden's network plugin, a stop that carries Diego's grace period, and a minimum confinement for the hypervisor. Some settings are cell-wide, such as the seccomp rule that denies vsock sockets, so the interface needs a way for a backend to state them.

We see three shapes for this interface.

| | Option 1, containerd shim v2 API | Option 2, OCI runtime command line | Option 3, new Garden interface |
|---|---|---|---|
| Fits runC | Yes, as the default runc v2 shim | Yes | Built in under every option |
| Fits the VM backends | Needs a VM shim, our own or Kata for QEMU | Needs a runtime binary that emulates the runc command line | Fits today's wrapper with little change |
| Ecosystem | The contract that RuntimeClass, Kata, and firecracker-containerd use | Garden and winc use it today | No other project implements it |
| Change to Garden | Generalize per-container runtime selection from one hardcoded runtime to any declared handler | A per-container runtime binary and a lifecycle path in containerd mode | A new protocol call at every branch point |
| Operator cost | Colocate the backend release, list its name, turn on `use_containerd_for_processes` | Colocate the binary, list its name, and turn containerd mode off or accept a lifecycle change | Colocate the backend and list its name |

We lean toward Option 1, selected per container by Garden, with a descriptor that each backend release renders into its own job directory. Garden already runs in containerd mode by default, and the option matches the ecosystem. We expect it to delete the sidecar fold, the diego-ssh guest gate, and the stderr metrics protocol. The lean has costs. No VM shim exists yet, the hypervisor leaves the Garden container unless the shim confines it, and `use_containerd_for_processes`, which is off by default, becomes effectively required for non-runC backends. We have not evaluated Kata for QEMU. This is a lean and not a decision, and under another option the release split and the descriptor change shape but not purpose.

## Backend registration and operator configuration

A backend release declares itself by rendering a descriptor into its own job directory, and Garden would read `/var/vcap/jobs/*/config/garden-backend.yml` at start. Any number of backends can register this way, and an operator adds one by colocating a job. Garden validates at start and fails closed, and the operator keeps a short `garden.execution_backends` allowlist on the garden job to name what the cell may run. Every field name in the descriptor is a proposal and not a schema.

The next diagram shows which BOSH release ships which piece.

```mermaid
flowchart TD
  subgraph GRR["garden-runc-release"]
    GJ["garden job with the generic backend framework"]
  end
  subgraph MVR["garden-runtime-microvm-release"]
    QJ["QEMU job"]
    FJ["Firecracker job"]
    ART["Launcher, guest kernels, hypervisors, guest tools"]
  end
  subgraph DR["diego-release"]
    RJ["rep job with the cell default setting"]
  end
  VOL["juicefs-release and the disk broker"]
  CFD["cf-deployment ops files"]
  QJ -->|"renders a descriptor"| GJ
  FJ -->|"renders a descriptor"| GJ
  ART --- QJ
  ART --- FJ
  GJ -->|"reports enabled backends"| RJ
  VOL -.->|"volumes"| MVR
  CFD -.->|"wires the cell group"| GJ
  CFD -.-> RJ
```

The release names are proposals. One microVM release carries both jobs, because the two hypervisors share the launcher, the guest init, the guest agent, and the guest disk tools.

For a segment, an operator edits the cell group that serves it. The example sets the segment's placement tag, then allows QEMU on the garden job and on the rep. The rep list MUST equal the garden list, and the instance group name is an example.

```yaml
- type: replace
  path: /instance_groups/name=diego-cell-sandbox/jobs/name=rep/properties/diego/rep/placement_tags?
  value: [agent-sandboxes]
- type: replace
  path: /instance_groups/name=diego-cell-sandbox/jobs/name=garden/properties/garden/execution_backends?
  value: [vm-qemu]
- type: replace
  path: /instance_groups/name=diego-cell-sandbox/jobs/name=rep/properties/diego/rep/execution_backends?
  value: [vm-qemu]
```

The operator then runs the three isolation segment commands, and once the rep setting exists, every app pushed into `my-space` would run on QEMU.

```bash
cf create-isolation-segment agent-sandboxes
cf enable-org-isolation my-org agent-sandboxes
cf set-space-isolation-segment my-space agent-sandboxes
```

The rep's cell default backend setting is proposed and has no name yet, so the example does not show it. It would sit beside `execution_backends` on the rep. The same two lists and that setting, applied to the foundation's shared cell group, would make a backend the default for the shared cells. A host also needs `/dev/kvm` with the `kvm` group. The proof of concept installs the hypervisors, kernels, and guest tools through a BOSH runtime config, which the backend release would replace with blobs. The [operator configuration page](rfc-draft-vm-execution-backends-on-diego-cells-operator-configuration.md) lists every option.

## Component changes

Under this proposal each component changes as follows.

- **Garden**\
  Garden MUST gain a generic backend framework with a descriptor loader, a fail-closed allowlist, per-container runtime selection driven by descriptors, deferred start, device and mount edits, a block-device grant for volumes, and the vsock deny rule as a declared cell requirement. The descriptor loader is not in the proof of concept. The VM launcher and its guest services SHOULD leave Garden for a backend release.

- **Diego**\
  The rep MUST gain a setting for the cell's default backend, with the new policy semantics described above. The executor carries the backend to Garden, and the rep keeps its rootfs check, the stop grace for VM apps, and the Docker image rootfs rule. The sidecar fold and the diego-ssh guest agent path stay while the wrapped-process mode lives.

- **Cloud Controller**\
  Cloud Controller needs no change.

- **Volume services**\
  The JuiceFS release and the BOSH disk broker are unchanged by the release split. They serve the data drive a VM guest takes, including a block mode in the broker.

- **BOSH releases**\
  A new microVM release SHOULD carry the launcher, the guest kernels for QEMU and Firecracker, a static busybox, guest disk tools, QEMU, `virtiofsd`, and Firecracker as blobs, with one job for each hypervisor. Separation needs a property or a link for the launcher path, which the garden job template fixes today.

- **cf-deployment**\
  New ops files SHOULD add a cell group for microVMs behind isolation segments.

## Security considerations

A VM container gets the `/dev/kvm` device node. Only the launcher that Garden itself wraps around the CF launcher carries the kvm group that opens the node. Every other process runs without `CAP_SETGID` and with `no_new_privileges`, and Garden filters the kvm group out of their supplementary groups.

The hypervisor runs inside a runC container under Garden's default AppArmor profile, with the container's seccomp filter and user namespace. QEMU also runs with its own seccomp sandbox and no monitor, and Firecracker starts from a thread with no capabilities and `no_new_privileges`. A shim MUST reproduce at least this confinement, because a weaker shim would lower isolation without anyone noticing.

Some tenant code would still run under runC on a VM segment cell. Buildpack staging would, because we propose to exempt the staging domain from the default, and so would a default `cf ssh` session unless the guest agent and the vsock deny rule are on, both of which are off by default. The proposal has to close that gap, and we do not claim that the VM boundary covers those paths.

The guest agent listens on vsock, and the host side of vsock is not tied to a container. When the agent is on, Garden denies vsock sockets, `io_uring`, and 32-bit system calls for every container on the cell, and it refuses to start the agent while any container lacks that rule. The wrapped-process mode gives one process extra groups, devices, and capabilities, based on a file that any colocated job can render, so colocating a backend job MUST be treated as granting it that privilege.

We did not assess side channels between guests or between a guest and the host. Our testing used nested virtualization, which is outside Firecracker's documented support matrix, and we do not claim that it represents a production host.

## Phased path

We propose three phases. The later phases depend on the choice of provider interface, and the first assumes our lean.

1. Agree the direction. The community chooses the provider interface and the selection model, and Garden and Diego maintainers discuss the shared plumbing.

2. Segments with one backend each. Generic fixes go upstream first, then the generic backend framework lands in Garden, and a microVM release that uses the wrapped-process mode ships. The rep gains a cell default with the new policy semantics, and cf-deployment gains the ops files.

3. Real shims. A VM shim, or Kata for QEMU, replaces the wrapped-process mode, and the mode is deprecated with a date. The sidecar fold and the diego-ssh guest gate go away.

Two upstream fixes do not depend on the interface choice. Our sftp exit status fix is filed as pull request 1223 against cloudfoundry/diego-release, and the AppArmor signal fix is filed as issue 420 and pull request 421 against cloudfoundry/garden-runc-release.

## Open questions

1. Which provider interface does the community choose, and if Option 1, does the RFC define the wrapped-process mode with an end date?

2. Does registration use a drop-in directory of descriptors, BOSH links, or both, and what are the descriptor's schema and version rule?

3. Does a VM backend's hypervisor have to run inside a Garden-built container, or may a shim run it on the host with its own confinement? What minimum confinement does the RFC require?

4. Should staging run on the cell's backend or on runC, and is a runC compile acceptable for an app that runs in a VM? How does the proposal close the gap for staging and a default `cf ssh` session?

5. Does a foundation whose tenants are not operators need a lock on who can change a space's isolation segment?

## Repositories and references

The proof of concept lives on forks under [github.com/fivetwenty-io](https://github.com/fivetwenty-io), on the branch `runtime-vm-execution-support` in each repository, and on `runtime-vm-execution-support-pdi` for the BOSH disk broker, which is not yet published. We say plainly where it is incomplete, where a claim is untested, and where we have only reasoned from the code. The affected repositories are garden-runc-release, diego-release, juicefs-release, and cf-bosh-disk-broker-release.

- **Supporting pages**\
  The [feature list](https://gist.github.com/wayneeseguin/7b6588c5e744f0bca1e0a4c6f3e533b4) and the [operator configuration page](rfc-draft-vm-execution-backends-on-diego-cells-operator-configuration.md).

- **Runtimes and sandboxes**\
  [containerd](https://github.com/containerd/containerd), [Kubernetes RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/), [Kata Containers](https://github.com/kata-containers/kata-containers), [Firecracker](https://github.com/firecracker-microvm/firecracker), and [firecracker-containerd](https://github.com/firecracker-microvm/firecracker-containerd).

- **Related Cloud Foundry work**\
  The GPU umbrella proposal in [community pull request 1635](https://github.com/cloudfoundry/community/pull/1635), and [RFC-0053 on dynamic disks](https://github.com/cloudfoundry/community/blob/main/toc/rfc/rfc-0053-dynamic-disks.md).
