# Architecture overview

Ogmakore separates three parts of the experience:

| Layer | Role |
| --- | --- |
| Chat and Work | Chat handles short exchanges. Work handles multi-step research and document tasks with inspectable sources and outputs. |
| Execution | The app aims to select the local model or a deterministic operation appropriate to the task. Local inference does not imply that deliberately invoking web research is offline. |
| Sources and artifacts | Research should distinguish what the sources establish from what they do not. Documents should be tested as exported files, not only through a preview. |

The initial support targets are Apple silicon and Intel Macs running Ventura. These are targets, not a published compatibility guarantee. The native tests need to cover the actual packaged model runtime and helpers on each architecture.

For what has been run and what remains open, see [Validation](VALIDATION.md).
