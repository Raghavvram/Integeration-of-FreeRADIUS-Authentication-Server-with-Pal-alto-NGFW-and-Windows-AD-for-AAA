      User Terminal
            │
            │ docker run <image> <command>
            ▼
┌──────────────────────────────┐
│        Docker Client         │  (User Mode)
│  - Parses CLI command        │
│  - Sends request to daemon   │
└─────────────┬────────────────┘
              │ REST API call (HTTP)
              ▼
┌────────────────────────────────────┐
│            Docker Daemon           │  (User Mode)
│     - Receives run request         │
│     - Pulls image if not cached    │
│     - Creates container object     │
│     - Communicates with            │
│     container runtime (containerd) │
└─────────────┬──────────────────────┘
              │ gRPC / API
              ▼
┌────────────────────────────────────┐
│   Container Runtime (containerd)   │ (User Mode)
│  - Initializes container lifecycle │
│  - Sets up networking and storage  │
│  - Prepares namespaces & cgroups   │
└─────────────┬──────────────────────┘
              │ syscalls / kernel interfaces
              ▼
┌──────────────────────────────┐
│ Kernel (Linux)               │  (Kernel Mode)
│ ┌─────────────────────────┐  │
│ │ Namespaces:             │  │
│ │ - PID                   │  │
│ │ - Network               │  │
│ │ - Mount                 │  │
│ │ - IPC                   │  │
│ │ - UTS                   │  │
│ │ - User                  │  │
│ └──────────┬──────────────┘  │
│            │                 │
│ ┌──────────▼───────────────┐ │
│ │ cgroups                  │ │
│ │ - CPU, Memory, IO limits │ │
│ └──────────┬───────────────┘ │
│            │                 │
│ ┌──────────▼──────────────┐  │
│ │ Container process       │  │
│ └─────────────────────────┘  │
└──────────────────────────────┘
              │
              ▼
Container process runs
with isolated namespaces
and resource limits
