# Architecture overview

Ogmakore separates three parts of the experience:

| Layer | Role |
| --- | --- |
| Chat and Work | Chat handles short exchanges. Work handles multi-step research and document tasks with inspectable sources and outputs. |
| Execution | The local runtime retrieves evidence, builds a bounded context, and routes each step to a deterministic operation or an installed model. |
| Sources and artifacts | Research distinguishes what the sources establish from what they do not. Documents should be tested as exported files, not only through a preview. |

## Execution: storage, memory and compute

1. **Storage: retrieve evidence.** For a question about a selected lease, the local index finds candidate clauses in that document. The answer can point back to the passage instead of asking the model to invent it.
2. **Memory: assemble the context.** The runtime brings together the question, selected passages and relevant follow-up. Document versions matter: a changed file can invalidate a result that depended on it. The model, settings and permissions also matter when reusing saved state. Model weights can be read in blocks; whether SSD prefetch improves latency is a separate measurement.
3. **Compute: run the appropriate step.** A column total can go through ordinary arithmetic without a model call; an explanation can use an installed model. The site describes local inference through llama.cpp on CPU or a compatible GPU via Metal. MLX and Core ML are separate optional paths, not a promise of availability or speed on every Mac. The resource governor checks memory pressure and thermal headroom before starting work. Invoking web research intentionally uses the network; local inference is not the same thing as offline web access.

### Why a small change should not rerun everything

The **Ogmakore Cognitive Compiler (OCC)** models a task as a directed acyclic graph: steps have explicit dependencies. The Delta check decides whether a prior result can be reused; the scheduler decides what can run when. In the site's two-invoice illustration, replacing invoice A can require reprocessing A and updating the combined summary, while the result for unchanged invoice B stays reusable. This illustrates the design, not an end-to-end speed claim.

### What is code, lab work, or research?

| Status on the Technology page | Scope |
| --- | --- |
| **Source / controlled tests** | Memory Engine (block reads), State Engine (document versions), Compute Engine (local inference). The Resource Governor is described as source. Code presence is not proof of performance or device compatibility. |
| **Lab** | Learning Engine: local adapters and distillation on controlled examples. Predictive Engine: a draft proposes tokens and the main model checks them; verification overhead can erase the gain. |
| **Research** | Expert Engine: anticipating which model experts to load, without overriding the model's routing. Distributed Engine / Mesh: handing off a whole task to an approved peer is distinct from splitting one model across devices. No pooled RAM, shipping availability, or verified distributed speedup is implied. |

For the 3.4.1 release candidate, [Validation](VALIDATION.md) records controller evidence for routing, source-backed research and PDF revision. The initial hardware targets are Apple silicon and Intel Macs running Ventura; the packaged runtime and helpers still need native release tests on both. See the [interactive Technology overview](https://ogmakore.com/technology) for the public diagrams.
