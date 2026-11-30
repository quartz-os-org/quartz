# quartz

The quartz operating system is built on Linux around a stable native userspace. Its
compatibility goal is to keep applications built against published and
tested interfaces running for ten years. The desktop, libc, init, and system
services ship in an atomic base. Applications can ship as AppImage-style
`.gem` files with their own Lisp configuration.

The x86-64 reference VM has a GNOME preview and a verified A/B boot and
rollback workflow on Btrfs. Weston remains available for development. The
next application milestone is to run
the same native executable across two releases with different service
implementations.

| Repository | Role | Status |
| --- | --- | --- |
| [quartz-system](https://github.com/quartz-os-org/quartz-system) | Reference OS source, image definitions, and Scheme build entry point | Reference VM |
| [quartz-deploy](https://github.com/quartz-os-org/quartz-deploy) | Base release staging, trial boots, and rollback | VM prototype |
| [quartz-contract](https://github.com/quartz-os-org/quartz-contract) | Public C ABI, specifications, and conformance tests | Planned |
| [mica](https://github.com/quartz-os-org/quartz-libc) | Native C library, runtime, and headers | Design |
| [libquartz](https://github.com/quartz-os-org/libquartz) | App-facing C library for OS services | Design |
| [quartz-core](https://github.com/quartz-os-org/quartz-core) | System policy, native services, and provider adapters | Design |
| [garnet](https://github.com/quartz-os-org/garnet) | Linux init and process supervisor | Design |
| [corundum](https://github.com/quartz-os-org/quartz-security) | Launch confinement, permission grants, and access brokering | Design |
| [gem](https://github.com/quartz-os-org/gem) | Bundle format, Lisp application metadata, and installation | Planned |
| [quartz-cli](https://github.com/quartz-os-org/quartz-cli) | Scheme shell and system command entry points | Planned |
| [gnome-shell](https://github.com/quartz-os-org/gnome-shell) | Reference desktop shell | Upstream fork |
| [mutter](https://github.com/quartz-os-org/mutter) | Reference desktop compositor | Upstream fork |

Start with the build instructions in `quartz-system` and the Btrfs VM guide
in `quartz-deploy`. The reference system README records the existing image
inputs for the future bootable ISO. The source repositories are independent
so the release pipeline can pin the exact component revisions it builds.
Each new quartz component gets its own Git repository. The reference
system assembles the components into an image.

Keep `main` on the desktop forks in sync with upstream using GitHub's
**Sync fork** action. Put quartz changes on separate branches and pin a
tested Shell and Mutter pair in the reference image.

[An Open Letter on Linux Compatibility](https://parallel-minds0.github.io/An-Open-Letter-on-Linux-Compatibility/)
