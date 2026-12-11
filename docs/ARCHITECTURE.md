# System Architecture

ALIN separates infrastructure, presentation, execution and data responsibilities.

## Components

| Component | Responsibility |
| --- | --- |
| Core | Application coordination and service lifecycle |
| Interface | Native presentation and interaction |
| Runtime | Scripting and module lifecycle |
| SDK | Extension contracts and runtime interfaces |
| Data | Input processing and structured data models |
| IPC | Communication between platform components |
| Protocol | Shared communication contracts |
| Storage | Persistent data and recovery |
| Platform | Operating-system integration |
| Security | Execution boundaries and resource ownership |
| Configuration | Application settings and persistence |
| Logging | Structured operational diagnostics |
| Launcher | Core connectivity and status requests |

## Execution Model

The runtime provides a dedicated environment for supported modules and embedded scripting.

Extension responsibilities are separated from application coordination through SDK contracts.

## Data Infrastructure

The data layer provides structured processing, validation, sequencing and domain models.

Persistent storage supports recorded data and research-oriented workflows.

## Development Boundaries

Distribution, update infrastructure and server-side capabilities remain areas of ongoing development.

Internal protocols and proprietary implementation details are not disclosed here.
