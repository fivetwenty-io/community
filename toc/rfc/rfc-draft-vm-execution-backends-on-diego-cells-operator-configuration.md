# Operator configuration

This page lists the exact operator configuration for VM execution backends on Cloud Foundry Diego cells, one component at a time, so that a working group can talk through every option. Each component section has a table of the options, one sample block that sets all of them, and a short note on what is worth debating. The last two sections give two small worked examples and the settings that an operator cannot change today.

The [draft RFC](rfc-draft-vm-execution-backends-on-diego-cells.md) proposes that an operator picks the execution backend, either QEMU or Firecracker microVMs beside runC, which stays the supported default. The operator sets it as the default for the shared cells, for an isolation segment, or for both, and apps do not choose. A follow-on RFC covers per-app selection and several backends on one cell. In the tables, the "RFC" column says "First" when the first RFC needs the option, "Both" when either model uses it, and "Follow-on" when it only matters once apps select a backend themselves.

Every option falls into one of three states, and the "State" column says which.

- **Exists, on by default.** The proof of concept code ships the option with a non-empty default, so a cell that lists a VM backend already uses it.

- **Exists, off by default.** The proof of concept code has the option, and its default leaves the behavior off or empty until an operator sets it.

- **Proposed, not built.** The first RFC needs these settings, and no code exists for them. There are two. The first is the rep's cell default backend setting, which has no name yet, so we do not give it one here. The second is the changed staging exemption semantics, where the default backend applies first, the policy check runs after it, and the exemption works by task domain alone. That second item changes the behavior of an existing setting and adds no new one.

We read every name, default, and allowed value below from the job specs on our proof of concept branches, and from the operations reference. Nothing here was run end to end on a cell for this page.

## Where each setting lands

The diagram shows which configuration goes to which component.

```mermaid
flowchart LR
    subgraph BOSH["BOSH Director"]
        RC["Runtime config for host prerequisites"]
        subgraph CG["Cell instance group, for example isolated-diego-cell"]
            PT["rep placement tag"]
            GJ["Garden job properties"]
            RJ["Rep job properties"]
        end
        AJ["Auctioneer job properties"]
    end
    subgraph CF["Cloud Foundry API"]
        CLI["cf CLI isolation segment commands"]
    end
    RC -->|"fetches artifacts for the listed backends"| GJ
    GJ -->|"must match"| RJ
    PT -->|"routes apps to this cell group"| RJ
    RJ -->|"advertises the backend list"| AJ
    CLI -->|"binds the segment to an org and a space"| PT
```

## Garden

Garden has 17 job properties for the VM backends, all on the `garden` job from the garden-runc release. Every VM setting except `execution_backends` and `deny_vsock` is refused at render time unless a `vm-*` entry is in `garden.execution_backends` or the value equals its default.

| Property | Type | Default | Allowed values | What it does | RFC | State |
|---|---|---|---|---|---|---|
| `garden.execution_backends` | list | `[]` | `vm-qemu`, `vm-firecracker`. `oci-runc` is refused, and duplicates are dropped. | Allowlist of the backends the cell offers beyond runC. It renders one `execution-backend` line per entry. | Both | Exists, off |
| `garden.vm_artifacts_dir` | string | `/var/vcap/data/vm-runtime/artifacts` | Absolute path | Host directory that holds the kernels, hypervisors, and busybox. The release does not populate it, so the host prerequisites do. | Both | Exists, used only when a VM backend is listed |
| `garden.vm_stack_tarballs` | list | `[]` | Absolute paths | Stack root filesystem tarballs that Garden turns into squashfs stack images. A VM container on an unlisted stack fails to create. | Both | Exists, off |
| `garden.vm_stack_wait_seconds` | integer | `20` | Positive integer | How long a create waits for a stack image that is still being built. It renders only when tarballs are set. | Both | Exists, on, with effect only when tarballs are set |
| `garden.vm_docker_rootfs` | string | `""` | Absolute path, or empty | Lets a VM container boot a Docker image, using this root filesystem as the base. | Both, optional | Exists, off |
| `garden.vm_docker_image_cache_dir` | string | `/var/vcap/data/vm-runtime/images` | Absolute path | Cache of guest images built from Docker images. It renders only when `vm_docker_rootfs` is set. | Both, optional | Exists, on, with effect only with Docker images |
| `garden.vm_docker_image_cache_bytes` | integer | `10737418240` | Positive integer | Size limit of that cache, with least-recently-used eviction. It renders only when `vm_docker_rootfs` is set. | Both, optional | Exists, on, with effect only with Docker images |
| `garden.deny_vsock` | boolean | `false` | `true`, `false` | Denies `socket(AF_VSOCK)` and `io_uring` for every container on the cell, and drops 32-bit x86 and x32 from the seccomp architectures. | Both | Exists, off |
| `garden.vm_guest_agent` | boolean | `false` | `true`, `false` | Runs `cf ssh` sessions, commands, and signals inside the guest through the guest agent. It requires `garden.deny_vsock`. | Both | Exists, off |
| `garden.vm_mirror_mounts` | boolean | `false` | `true`, `false` | Carries the container's bind mounts into the guest, such as the service binding directory. | Both | Exists, off |
| `garden.vm_full_memory_limit` | boolean | `false` | `true`, `false` | Gives the guest the whole app memory limit. Each VM then uses about 100 to 130 MiB more than Diego accounts for. | Both, tuning | Exists, off |
| `garden.vm_max_vcpus` | integer | `0` | `0` or a positive integer | Caps the guest vCPUs. Zero means one vCPU per allowed CPU, up to 32. | Both, tuning | Exists, off |
| `garden.vm_qemu_sandbox` | string | `on,obsolete=deny,elevateprivileges=deny,spawn=deny,resourcecontrol=deny` | One-line string, or `""` to turn it off | The QEMU `-sandbox` option. Firecracker ignores it. | Both | Exists, on |
| `garden.vm_block_volumes` | boolean | `false` | `true`, `false` | Gives a VM container the BOSH disk block device that a `pdi:` bind mount names. | Both, volume services only | Exists, off |
| `garden.vm_volume_shares` | boolean | `false` | `true`, `false` | Lets a `vm-qemu` app ask for a virtiofs share through `VM_VOLUMES`. | Both, volume services only | Exists, off |
| `garden.vm_volume_sync_mounts` | boolean | `true` | `true`, `false` | When `false`, journaled ext4 volumes mount without `sync` and `dirsync`. | Both, volume services only | Exists, on |
| `garden.vm_volume_handoff` | boolean | `false` | `true`, `false` | Hands a private disk image to the replacement instance, which stops the old guest early. | Both, volume services only | Exists, off |

Here is one sample that sets every Garden option, written as a BOSH ops file for an instance group named `diego-cell`.

```yaml
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/execution_backends?, value: [vm-qemu, vm-firecracker]}   # backends this cell offers, default []
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_artifacts_dir?, value: /var/vcap/data/vm-runtime/artifacts}   # where the host prerequisites put hypervisors and kernels, this is the default
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_stack_tarballs?, value: [/var/vcap/packages/cflinuxfs4/rootfs.tar]}   # example stack tarball, default []
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_stack_wait_seconds?, value: 20}   # wait for a stack image still building, this is the default
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_docker_rootfs?, value: /var/vcap/packages/cflinuxfs4/rootfs.tar}   # example base for Docker apps, default empty
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_docker_image_cache_dir?, value: /var/vcap/data/vm-runtime/images}   # Docker guest image cache, this is the default
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_docker_image_cache_bytes?, value: 10737418240}   # cache size limit in bytes, this is the default
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/deny_vsock?, value: true}   # default false, required by vm_guest_agent
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_guest_agent?, value: true}   # default false, cf ssh runs inside the guest
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_mirror_mounts?, value: true}   # default false, bind mounts reach the guest
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_full_memory_limit?, value: true}   # default false, guest sees the whole limit
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_max_vcpus?, value: 0}   # default 0, one vCPU per allowed CPU up to 32
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_qemu_sandbox?, value: "on,obsolete=deny,elevateprivileges=deny,spawn=deny,resourcecontrol=deny"}   # QEMU sandbox option, this is the default
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_block_volumes?, value: true}   # default false, BOSH disk block mode
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_volume_shares?, value: true}   # default false, virtiofs shares for vm-qemu only
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_volume_sync_mounts?, value: true}   # default true, sync mounts for ext4 volumes
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=garden/properties/garden/vm_volume_handoff?, value: false}   # default false, private disk handoff to the replacement
```

Three limits are worth discussing. Setting `garden.deny_vsock` stops every 32-bit program on the cell, in every container including runC apps, so a segment that also runs older binaries needs a check first. Firecracker never serves virtiofs shares, so `vm_volume_shares` only helps `vm-qemu` apps. The guest agent applies to both VM backends, and our parity checks ran `cf ssh` through it on QEMU and on Firecracker. The `/dev/vhost-vsock` device that the spec mentions is a detail of the QEMU path, and a QEMU cell without that device runs the guest without the agent.

## Diego rep and auctioneer

The rep has three VM properties and the auctioneer has one. We also list two stock rep properties that a VM cell group depends on.

| Property | Type | Default | Allowed values | What it does | RFC | State |
|---|---|---|---|---|---|---|
| `diego.rep.execution_backends` | list | `[]` | `oci-runc`, `vm-qemu`, `vm-firecracker` | Backends the cell advertises. The rep refuses a workload that selects a backend not on the list. Set it equal to the Garden list. | Both | Exists, off, so the cell offers only runC |
| `diego.rep.required_execution_backends` | list | `[]` | The same names. Every entry other than `oci-runc` must also be in the offered list. | The cell runs only workloads that select one of these backends, and a workload that selects none fails placement. | Follow-on today. The first RFC needs it only after the cell default exists. | Exists, off |
| `diego.rep.required_execution_backends_exempt_task_domains` | list of non-empty strings | `["cf-app-staging"]` | Non-empty strings | Task domains exempt from the requirement, but only when the app that the task builds selects a required backend. | Follow-on today. The first RFC changes its semantics. | Exists, on, with effect only when the required list is set. The new semantics are proposed, not built. |
| `diego.auctioneer.execution_backend_lookup_timeout` | duration string | `"5s"` | A duration | How long one auction round waits for BBS to say which backend a workload selects. The lookup is skipped when no cell advertises a policy. | Follow-on today. We have not settled whether the first RFC needs it. | Exists, on |
| `diego.rep.placement_tags`, stock | list | `[]` | Strings, but none may start with `execution-backend.` | The isolation segment tag. The rep reserves the prefix for its own policy tags. | First | Stock, off |
| `containers.set_cpu_weight`, stock | boolean | `false` | `true`, `false` | A stock rep property that the upstream spec marks experimental. Proof of concept deployments turn it on beside `vm_full_memory_limit`, and we have not verified why. | Both, optional | Stock, off |

The proposed cell default backend is a rep setting, and it belongs in this table once it has a name. The proof of concept has only a per-app environment variable, so it has nothing to show for that setting yet. The branch adds no executor property.

Here is one sample that sets every option. The rep lines assume the instance group `diego-cell`. We found no cf-deployment manifest in our sources that confirms which instance group runs the auctioneer, so the sample uses a placeholder.

```yaml
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=rep/properties/diego/rep/execution_backends?, value: [vm-qemu, vm-firecracker]}   # must equal garden.execution_backends on this cell
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=rep/properties/diego/rep/required_execution_backends?, value: []}   # default empty, for example [vm-qemu] to require VM isolation
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=rep/properties/diego/rep/required_execution_backends_exempt_task_domains?, value: [cf-app-staging]}   # this is the default
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=rep/properties/diego/rep/placement_tags?, value: [example-segment]}   # stock isolation segment tag, default empty
- {type: replace, path: /instance_groups/name=diego-cell/jobs/name=rep/properties/containers/set_cpu_weight?, value: true}   # stock and experimental, default false
- {type: replace, path: /instance_groups/name=<auctioneer-instance-group>/jobs/name=auctioneer/properties/diego/auctioneer/execution_backend_lookup_timeout?, value: "5s"}   # this is the default
```

The rep turns its three lists into reserved placement tags and sends them in its cell presence, which is why a tag that starts with `execution-backend.` is refused. An empty `execution_backends` list leaves the cell offering only runC, so a cell whose rep list does not match its Garden list will refuse VM work that Garden could run. We should also decide whether the first RFC keeps the lookup timeout at all, because placement by isolation segment tag does not need the auctioneer to look up a backend.

## Host prerequisites

Host prerequisites have no BOSH job property. They come from one runtime config, plus a few facts about the host that the config does not set. The runtime config adds the os-conf `pre-start-script` job as an addon named `vm-execution-artifacts`. The script reads the `execution-backend` lines in Garden's rendered config and fetches only what those backends need, so it does nothing on a cell that lists no VM backend.

| Item | Type | Default | Allowed values | What it does | RFC | State |
|---|---|---|---|---|---|---|
| os-conf release | release version | none | `23.0.4` is the version we used | Supplies the `pre-start-script` job. Upload it before the config. | Both | Exists, off until the config is applied |
| Addon `vm-execution-artifacts` | addon name | none | Any name | Carries the provisioning script on the cells it includes. | Both | Exists, off until the config is applied |
| Addon `include.deployments` | list | none | Deployment names | Limits the addon to your deployment. | Both | Exists, off until the config is applied |
| Addon `include.jobs` | list | none | Job and release pairs | Matches every instance group that runs the `garden` job from the garden-runc release, so a new cell group needs no edit. | Both | Exists, off until the config is applied |
| Provisioning script `properties.script` | string | none | A bash script | Installs QEMU, busybox, and virtiofsd from apt, and fetches Firecracker, kernels, e2fsprogs, and squashfs-tools. | Both | Exists, off until the config is applied |
| `VM_RUNTIME_BUDGET_SECONDS` | integer, in the script | `900` | Positive integer | Time budget for the script. We did not verify where an operator sets the override. | Both | Exists, on |
| Host facts | not configurable by this config | not applicable | not applicable | `/dev/kvm` must be `crw-rw---- root:kvm`, a `kvm` group must exist, and an AMD cell needs nested virtualization turned on. | Both | Prerequisite, not set by the config |

The cell also needs outbound internet access and the tools `curl`, `install`, `sha256sum`, `dpkg-deb`, `apt-get`, `awk`, `tar`, and `gzip`. The script does not set KVM group membership, load kernel modules, or touch `/dev/kvm`. The Garden daemon resolves the `kvm` group by name, and when it cannot, it disables the VM backends.

Here is a sample that sets every item above. The script body is a placeholder for the provisioning script from the proof of concept deployments.

```yaml
# bosh update-config --type runtime --name runtime-vm-execution <this-file>   # apply it to the Director
releases:
- name: os-conf                        # release that supplies pre-start-script
  version: 23.0.4                      # the version we used, upload it first
addons:
- name: vm-execution-artifacts         # addon name
  jobs:
  - name: pre-start-script             # job that runs before the cell starts
    release: os-conf                   # release the job comes from
    properties:
      script: |
        #!/bin/bash
        # provisioning script, inert when no backend is listed
        # VM_RUNTIME_BUDGET_SECONDS defaults to 900 inside the script
  include:
    deployments: [<deployment-name>]   # limit the addon to this deployment
    jobs:
    - {name: garden, release: garden-runc}   # every instance group that runs garden
```

Two points deserve discussion. The script needs internet access from every cell, which an air-gapped foundation cannot give, so we should decide whether the artifacts come from a BOSH release or a mirror. The Garden release does not populate the artifacts directory, which is why the VM backends depend on this config at all.

## The isolation segment cell group

The isolation segment cell group adds no new property. It is a second cell instance group that sets the stock `diego.rep.placement_tags` property, and it repeats the VM properties from the Garden and rep sections. In our proof of concept deployments the second group is a full copy of the base cell group with its own name and instance count, and the VM properties repeat in one block. A group without a placement tag is not an isolation segment. A genesis kit can render the tag from its `isolation_segments` parameter, and its init script creates the segments.

| Property | Type | Default | Allowed values | What it does | RFC | State |
|---|---|---|---|---|---|---|
| `diego.rep.placement_tags` on the segment group | list | `[]` | Strings that do not start with `execution-backend.` | The tag that routes apps in an isolation segment to this cell group. The tag name must match the segment name in Cloud Controller. | First | Stock, off |

```yaml
- {type: replace, path: /instance_groups/name=isolated-diego-cell/jobs/name=rep/properties/diego/rep/placement_tags?, value: [example-segment]}   # stock property, default empty, the tag is an example
```

One question for the group is whether the cell default backend setting lives next to this tag on the same job. The other is how an operator keeps two copies of the VM properties from drifting apart, since the proof of concept repeats them by hand.

## Cloud Controller and the cf CLI

No Cloud Controller change is needed for the first RFC. The operator uses three stock cf commands to bind a segment to an organization and a space.

| Option | Type | Default | Allowed values | What it does | RFC | State |
|---|---|---|---|---|---|---|
| `cf create-isolation-segment` | command | not applicable | A segment name that equals the cell placement tag | Creates the segment. | First | Stock |
| `cf enable-org-isolation` | command | not applicable | An organization and a segment | Lets the organization use the segment. | First | Stock |
| `cf set-space-isolation-segment` | command | not applicable | A space and a segment | Places the space's apps on the segment's cells. | First | Stock |

```bash
cf create-isolation-segment example-segment            # create the segment, the name equals the placement tag
cf enable-org-isolation <org-name> example-segment     # allow the organization to use it
cf set-space-isolation-segment <space-name> example-segment   # run this space's apps on those cells
```

Under the first RFC an app sets nothing, so the cf commands are the only operator action outside BOSH.

## Volume services

Volume services need no property of their own beyond the four Garden volume flags in the Garden table, which are `vm_block_volumes`, `vm_volume_shares`, `vm_volume_sync_mounts`, and `vm_volume_handoff`. They matter only when apps use data volumes. One more setting sits on the BOSH disk broker, not on Garden.

| Property | Type | Default | Allowed values | What it does | RFC | State |
|---|---|---|---|---|---|---|
| `plans`, with `attach_mode` on a plan, in the bosh-disk-broker job | list of plans | not verified | `attach_mode: block` is the value we know | Serves a plan in block mode, so that a VM container receives the disk as a block device. | Both | Exists, off |

```yaml
- type: replace   # a plan in the broker job's plans property, other plan fields omitted
  path: /instance_groups/name=<broker-instance-group>/jobs/name=bosh-disk-broker/properties/plans?
  value:
  - attach_mode: block   # serve this plan in block mode, the only value we verified
```

The block mode pairs with `garden.vm_block_volumes` on the cell, so a plan in block mode on a cell without that flag has no device to hand over. We did not verify the plan's other fields, the property's default, or the allowed values of `attach_mode` beyond `block`, so the sample shows the one field.

## Worked example, a QEMU isolation segment

Both examples assume that `isolated-diego-cell` already exists as a copy of `diego-cell`. The first ops file sets the QEMU backend, and the second sets Firecracker. In both, the YAML comment marks where the proposed cell default backend setting would go.

```yaml
# qemu-segment.yml
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=rep/properties/diego/rep/placement_tags?
  value: [qemu-segment]               # routes the segment's apps to this cell group
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/execution_backends?
  value: [vm-qemu]                    # Garden offers QEMU
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/vm_stack_tarballs?
  value: [/var/vcap/packages/cflinuxfs4/rootfs.tar]   # stack image source, example path
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/deny_vsock?
  value: true                         # required by the guest agent, stops 32-bit programs
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/vm_guest_agent?
  value: true                         # cf ssh runs inside the guest
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/vm_mirror_mounts?
  value: true                         # service bindings reach the guest
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=rep/properties/diego/rep/execution_backends?
  value: [vm-qemu]                    # must equal the Garden list
# The cell default backend setting is proposed, not built. It would go here, on the rep job.
```

```bash
cf create-isolation-segment qemu-segment                  # create the segment
cf enable-org-isolation <org-name> qemu-segment           # allow the organization
cf set-space-isolation-segment <space-name> qemu-segment  # run the space's apps on the QEMU cells
```

## Worked example, a Firecracker isolation segment

This example leaves out the virtiofs shares, because Firecracker never serves them.

```yaml
# firecracker-segment.yml
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=rep/properties/diego/rep/placement_tags?
  value: [firecracker-segment]        # routes the segment's apps to this cell group
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/execution_backends?
  value: [vm-firecracker]             # Garden offers Firecracker
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/vm_stack_tarballs?
  value: [/var/vcap/packages/cflinuxfs4/rootfs.tar]   # stack image source, example path
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/deny_vsock?
  value: true                         # required by the guest agent
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/vm_guest_agent?
  value: true                         # cf ssh runs inside the guest
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/vm_mirror_mounts?
  value: true                         # service bindings reach the guest
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=garden/properties/garden/vm_full_memory_limit?
  value: true                         # guest sees the whole limit, costs extra memory per VM
- type: replace
  path: /instance_groups/name=isolated-diego-cell/jobs/name=rep/properties/diego/rep/execution_backends?
  value: [vm-firecracker]             # must equal the Garden list
# The cell default backend setting is proposed, not built. It would go here, on the rep job.
```

```bash
cf create-isolation-segment firecracker-segment                  # create the segment
cf enable-org-isolation <org-name> firecracker-segment           # allow the organization
cf set-space-isolation-segment <space-name> firecracker-segment  # run the space's apps on the Firecracker cells
```

## Settings with no operator option today

These settings are fixed in code or by the release, and an operator cannot change them with a property.

- The launcher path is fixed at `/var/vcap/packages/guardian/bin/vm-launch`, and there is no property for it.

- The KVM group id flag `--vm-kvm-gid` defaults to 0, so Garden looks up the host `kvm` group by name. The job has no property for it.

- The stack image cache directory flag `--vm-stack-cache-dir` defaults to `/var/vcap/data/vm-runtime/stacks`, and the job has no property for it.

- The virtiofsd path is fixed at `/opt/garden-vm/artifacts/virtiofsd/virtiofsd-wrapper`, so the wrapper must sit there before an app asks for a share.

- The guest memory reserve is fixed at 128 MiB for QEMU and 96 MiB for Firecracker, plus 2 MiB for each GiB of the limit. The operations reference documents these numbers, and we did not find them in the spec. Only `garden.vm_full_memory_limit` changes how the reserve counts.

- We found no option for the guest console or the drive cache mode in the job spec or in the Garden flags we read. We did not search the `vm-launch` source, so a fixed value there stays unverified.

- The `garden-default` AppArmor profile gains two signal rules on every cell, and no property turns them off.

- The rep's reserved tag prefix `execution-backend.` is fixed, and the rep refuses any placement tag that starts with it.
