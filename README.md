# xmip-core-demote

Demotion: writing Message Context values back out, into the payload through a
compiled path or onto a surface the artifact writes: a header or metadata of
the Stream, its envelope, a transport property. Which surface a value is
written onto is the `DemotionTarget`, and it decides the cost: writing into
the payload changes the Stream and so produces a new one; writing into a
transport property changes only the envelope. A `Demotion` into the payload
is compiled once through the path engine (`Demotion::compile`, `None` for
every other target), and `apply_to_structure` writes every compiled one into
one `path::Rewriting`, which opens the Stream once and writes the new one
once.

Demotion is not promotion in reverse for free: it is the one direction that
can create a Stream. It does not decide what to write; a Path and a Content
Selector do. The standard Demote unit runs at send; no node runs it yet, as
steps on Ports and Locations are
[decided, not built](../../../../doc/architecture/estate-map.md#artifact-steps).

`doc/architecture/runtime-model.md` section 9 governs it, and the selector
language is [content-selector.md](../promote/doc/content-selector.md);
`architecture.toml` carries the maturity.
