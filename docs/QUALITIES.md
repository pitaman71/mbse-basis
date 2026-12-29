<!-- nav -->
[← Principles](PRINCIPLES.md) · [Home](../README.md) · [The mbse basis →](README.md)

# Qualities

The first tier of the design spec: how a persona, human or agent, instinctively assesses the product's value, against
a rubric that seems natural to them. A quality says neither what the product does nor how. Features confer qualities;
principles serve them.

## Index

- <a id="QUA-001"></a>**QUA-001: AI and humans in the loop** · adopted · AI and humans are always in the loop at every step. *Conferred by*
  [FEA-017: AI in the loop via the model trace](features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](features/README.md#FEA-018),
  [FEA-021: every generation ambiguity a parameter](features/FEA-021.md), [FEA-059: transforms of models, applied step by step and certified](features/README.md#FEA-059), [FEA-026: deterministic object identity](features/FEA-026.md), [FEA-030: clean mutation-based transactional API](features/FEA-030.md), [FEA-041: agent chat integration](features/FEA-041.md), [FEA-049: MCP integration](features/FEA-049.md).
- <a id="QUA-002"></a>**QUA-002: open-world models** · adopted · Models are open-world by default, allowing incremental addition of detail
  that transits from descriptive to prescriptive. *Conferred by* [FEA-020: refinable models](features/README.md#FEA-020),
  [FEA-023: patterns over data](features/FEA-023.md).
- <a id="QUA-003"></a>**QUA-003: no second-order inventions** · adopted · The project avoids second-order inventions ([VOC-027: second-order invention](VOCABULARY.md#VOC-027)). *Conferred by* [FEA-043: interoperation with imported datatypes](features/FEA-043.md).
- <a id="QUA-004"></a>**QUA-004: models as an alternative representation of source code** · adopted · Models are a concise, precise, comprehensive and neutral alternative
  representation for source code. *Conferred by* [FEA-008: expressive program models](features/README.md#FEA-008), [FEA-009: layered interaction models](features/README.md#FEA-009),
  [FEA-022: code generation](features/README.md#FEA-022).
- <a id="QUA-005"></a>**QUA-005: an opinionated paradigm** · adopted · The project invents a modeling paradigm, constructs and a framework, and
  does so in an opinionated manner.
- <a id="QUA-006"></a>**QUA-006: the same in every language** · proposed · A model means the same, and every operation on it gives the same result,
  in every implementation language. *Conferred by* [FEA-019: equivalent implementations](features/README.md#FEA-019), [FEA-032: schema loading and wire alignment](features/FEA-032.md), [FEA-036: serialization behavior is consistent across bindings and generated source code](features/FEA-036.md), [FEA-060: schemas and singletons declared in code by global constructors](features/FEA-060.md).
- <a id="QUA-007"></a>**QUA-007: one paradigm at every level of a system** · proposed · One modeling paradigm represents a system at every level, from hardware
  to community, and the interfaces between levels. *Conferred by* [FEA-010: system behavior](features/README.md#FEA-010) to [FEA-016: community behavior](features/README.md#FEA-016), and [FEA-037: the framework built on its own protocols](features/FEA-037.md).
- <a id="QUA-008"></a>**QUA-008: usable without code** · proposed · Any model is usable without code written for it: browsed, inspected,
  edited and persisted from its schemas alone. *Conferred by* [FEA-001: schema-driven UI](features/FEA-001.md), [FEA-003: no-code logical views](features/FEA-003.md) to [FEA-007: property kinds](features/FEA-007.md),
  [FEA-025: serialization behavior conventions in schema](features/FEA-025.md), [FEA-027: mutations as queries](features/FEA-027.md), [FEA-028: one Store interface, lazy by default](features/FEA-028.md), [FEA-029: excluding imperative visitor expressions](features/FEA-029.md), [FEA-034: analytic behavior conventions in schema](features/FEA-034.md), [FEA-031: schemas as extensible data](features/FEA-031.md), [FEA-033: model parameters](features/FEA-033.md), [FEA-038: no-code secure services](features/FEA-038.md) to [FEA-040: tenancy](features/FEA-040.md), [FEA-042: constraint enforcement in place of bespoke workarounds](features/FEA-042.md), [FEA-044: demo apps](features/FEA-044.md) to [FEA-048: date/time dialect](features/FEA-048.md), and [FEA-050: a React Native UI stack](features/FEA-050.md) to [FEA-055: a Vue UI stack](features/FEA-055.md).
- <a id="QUA-009"></a>**QUA-009: modeling provides clean separation of applications across constructs** · proposed · Each
  modeling construct has one clean application, so that what a model means does not depend on how a construct is
  stretched to serve another's. *Conferred by* [FEA-035: clean modeling separation between value objects and reference objects](features/FEA-035.md).
- <a id="QUA-010"></a>**QUA-010: every repository works alike** · proposed · An engineering persona, a contributor human or
  agent, who knows how one mbse repository is worked in can work in any other without learning local customs, and
  work done in parallel does not collide. *Conferred by* no feature yet; *served by* the principles that govern the
  work ([Principles](PRINCIPLES.md)): [PRI-011: the lowest repository that can own it](PRINCIPLES.md#PRI-011), [PRI-016: guidance written once](PRINCIPLES.md#PRI-016), [PRI-029: parallel work in polyrepo workspaces](PRINCIPLES.md#PRI-029), [PRI-031: the version is the contract](PRINCIPLES.md#PRI-031) to [PRI-033: work lands by branch and pull request](PRINCIPLES.md#PRI-033), [PRI-035: tests are notebooks: one suite each, the same case IDs in the same order in both languages](PRINCIPLES.md#PRI-035) and [PRI-041: a new repository starts in the conventions](PRINCIPLES.md#PRI-041).
- <a id="QUA-011"></a>**QUA-011: fully responsive views** · proposed · Views are fully responsive balancing window
  resize, proportionate initial allocation of major display sections, value abbreviation, and font scaling.
  *Conferred by* [FEA-001: schema-driven UI](features/FEA-001.md).
- <a id="QUA-012"></a>**QUA-012: auto-scrolling views** · proposed · Auto scrolling on all views. *Conferred by*
  [FEA-001: schema-driven UI](features/FEA-001.md).
- <a id="QUA-013"></a>**QUA-013: device-native gestures** · proposed · Views prefer device-native gestures (esp.
  pinch/scroll/pan/zoom). *Conferred by* [FEA-001: schema-driven UI](features/FEA-001.md).
- <a id="QUA-014"></a>**QUA-014: precise typing for bespoke and generated source code** · proposed · Bespoke and
  generated code make maximal effective use of types in statically and dynamically typed languages. Type hints in
  generated code can be selectively enabled/disabled to the degree the language efficiently supports such controls.
  *Conferred by* [FEA-060: schemas and singletons declared in code by global constructors](features/FEA-060.md), [FEA-061: decoupled client code](features/FEA-061.md); *served by* [PRI-015: concrete references are programmatic](PRINCIPLES.md#PRI-015) and [PRI-010: proxies and generated code read alike](PRINCIPLES.md#PRI-010).
- <a id="QUA-015"></a>**QUA-015: docs organized semantically, without drift** · adopted · "Docs maintain an efficient
  semantic organization and avoid semantic drift", as the user stated it (2026-11-12). *Conferred by*
  [FEA-057: documentation organized by semantic role](features/FEA-057.md); *served by* [PRI-045: docs optimized for efficient representation and selective consumption](PRINCIPLES.md#PRI-045) and [PRI-016: guidance written once](PRINCIPLES.md#PRI-016).
- <a id="QUA-016"></a>**QUA-016: opinionated about how, inclusive about with what** · adopted · "MBSE frameworks are
  opinionated about how they integrate but inclusive about with what they integrate", as the user stated it
  (2026-11-12): one way of integrating, with any database, service, language or licence. *Relates to*
  [QUA-005: an opinionated paradigm](#QUA-005). *Conferred by* no feature yet; *served by* [PRI-043: framework interfaces authoritative and versatile](PRINCIPLES.md#PRI-043).
- <a id="QUA-017"></a>**QUA-017: distributed or local, decided at runtime** · adopted · "Distributed vs. local
  operation is a runtime decision that is mostly opaque to program code", as the user stated it (2026-11-12).
  *Conferred by* [FEA-028: one Store interface, lazy by default](features/FEA-028.md), [FEA-061: decoupled client code](features/FEA-061.md); *served by* [PRI-043: framework interfaces authoritative and versatile](PRINCIPLES.md#PRI-043).
- <a id="QUA-018"></a>**QUA-018: lazy or eager, decided at runtime** · adopted · "Degrees of lazy and eager operation is
  a runtime decision that is mostly opaque to program code", as the user stated it (2026-11-12). *Conferred by*
  [FEA-028: one Store interface, lazy by default](features/FEA-028.md); *served by* [PRI-043: framework interfaces authoritative and versatile](PRINCIPLES.md#PRI-043).
- <a id="QUA-019"></a>**QUA-019: docs point clearly to the source of truth** · adopted · "Docs representations prefer
  clear arrow towards source of truth > durable + comprehensive + precise > efficient for selective consumption by
  humans and agents > strictly orthogonal/hierarchical", as the user stated it (2026-11-12). *Conferred by*
  [FEA-057: documentation organized by semantic role](features/FEA-057.md); *served by* [PRI-045: docs optimized for efficient representation and selective consumption](PRINCIPLES.md#PRI-045) and [PRI-016: guidance written once](PRINCIPLES.md#PRI-016).
- <a id="QUA-020"></a>**QUA-020: docs without problematic repetition** · adopted · "Docs minimize problematic
  proliferation of repetition", as the user stated it (2026-11-12). *Relates to* [QUA-019: docs point clearly to the source of truth](#QUA-019), which ranks a
  clear arrow to the source of truth above it. *Conferred by* [FEA-057: documentation organized by semantic role](features/FEA-057.md); *served by*
  [PRI-045: docs optimized for efficient representation and selective consumption](PRINCIPLES.md#PRI-045) and [PRI-016: guidance written once](PRINCIPLES.md#PRI-016).
- <a id="QUA-021"></a>**QUA-021: state, computation and agency separated** · adopted · "MBSE repo source code and
  generated source code provide a clean separation (of classes) between state, computation, and agency", as the user
  stated it (2026-11-17). *Relates to* [QUA-014: precise typing for bespoke and generated source code](#QUA-014), a quality of the same code.
  *Conferred by* no feature yet.

## Earlier IDs

[QUA-001: AI and humans in the loop](#QUA-001) to [QUA-005: an opinionated paradigm](#QUA-005) restate features of the first draft, which moved here:

| Earlier | Now |
|---|---|
| F-001, F-002 | [QUA-001: AI and humans in the loop](#QUA-001), with [FEA-017: AI in the loop via the model trace](features/README.md#FEA-017) and [FEA-018: humans in the loop via the model trace](features/README.md#FEA-018) |
| F-003 | [QUA-005: an opinionated paradigm](#QUA-005) |
| F-004 | [QUA-003: no second-order inventions](#QUA-003) |
| F-005, F-007 | [QUA-002: open-world models](#QUA-002), with [PRI-020: no constraint, any configuration](PRINCIPLES.md#PRI-020) and [PRI-021: refinement by constraint](PRINCIPLES.md#PRI-021) |

## Open items

- **[QUA-005: an opinionated paradigm](#QUA-005)'s tier.** F-003 moved here by an agent's reading, not by the examples that set the tiers; confirm it is
  a quality rather than a principle.

---

<!-- nav -->
[← Principles](PRINCIPLES.md) · [Home](../README.md) · [The mbse basis →](README.md)
