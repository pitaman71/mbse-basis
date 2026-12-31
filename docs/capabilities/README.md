<!-- nav -->
[← Features](../features/README.md) · [Home](../README.md) · [Principles →](../PRINCIPLES.md)

# Capabilities

The third tier of the design spec: an increment of utility within a feature, how in a coming release the product
solves a problem, circumscribing the part of the problem space it can solve. A feature's capabilities enumerate, in
full, how it is met; a capability has no capabilities below it. A capability is planned for one release, and
may have tasks; what remains after its release is another capability, not the same one again ([the
basis](../README.md#the-design-spec), scope is enumerated by capabilities and contained by features). **Current** says whether each is met and where that was checked, so that build status lives here rather
than in each repository's design document.

## Index

### Open-world models

- <a id="CAP-025"></a>**[CAP-025: nothing mandatory but by constraint](CAP-025.md)** · proposed · Nothing in a schema's content is mandatory but by
  a constraint, the open-world default ([PRI-020: no constraint, any configuration](../PRINCIPLES.md#PRI-020)) applied to schemas (checked as [CAP-029: three-valued constraint checking](CAP-029.md) says). *Implements* [FEA-020: refinable models](../features/README.md#FEA-020).
  - **Current**: met in mbse-schemas 0.10.0; its dependents to assess.
- <a id="CAP-033"></a>**[CAP-033: undeclared properties preserved](CAP-033.md)** · proposed · Properties a schema does not declare are preserved when data is read,
  and written back as read. *Implements*: none (see Open items). *Applies* [PRI-002: any schemas preserve source data, don't lose it](../PRINCIPLES.md#PRI-002).
  - **Current**: not met.
- <a id="CAP-034"></a>**[CAP-034: schemas specialized by classifier intersection and union](CAP-034.md)** · proposed · A module declares subtypes of a
  schema it does not own by intersecting and uniting classifiers, as KerML and SysML v2 do, with qualified extension
  properties. *Implements* [FEA-020: refinable models](../features/README.md#FEA-020).
  - **Current**: not met.
- <a id="CAP-035"></a>**[CAP-035: schema evolution](CAP-035.md)** · proposed · A schema evolves so that data written for it stays valid. *Implements*
  [FEA-020: refinable models](../features/README.md#FEA-020).
  - **Current**: not met.
- <a id="CAP-029"></a>**[CAP-029: three-valued constraint checking](CAP-029.md)** · proposed · Constraints are checked, three-valued. *Implements* [FEA-020: refinable models](../features/README.md#FEA-020), [FEA-023: patterns over data](../features/FEA-023.md).
  - **Current**: met in mbse-patterns 0.9.1, on mbse-schemas 0.10.0 (its validators; the VAL suites), whose code
    mbse-patterns 0.10.0 removes; in their place, mbse-schemas' validation is blocked on [CAP-142: expressions evaluated in queries](CAP-142.md#blocked).
- <a id="CAP-042"></a>**[CAP-042: data generated from constraints](CAP-042.md)** · proposed · Data is generated from constraints: sampled, and pseudorandom.
  *Implements* [FEA-020: refinable models](../features/README.md#FEA-020), [FEA-023: patterns over data](../features/FEA-023.md).
  - **Current**: met in mbse-patterns 0.9.1, on mbse-schemas 0.10.0 (sampling and generators, 0.3, 0.4; the GEN
    suites), whose code mbse-patterns 0.10.0 removes; not met there yet, and rejecting a draw by its `requires` is
    blocked on [CAP-142: expressions evaluated in queries](CAP-142.md#blocked).
- <a id="CAP-043"></a>**[CAP-043: constraints resolved in any direction](CAP-043.md)** · adopted · Constraints are resolved in any direction. *Implements* [FEA-020: refinable models](../features/README.md#FEA-020).
  - **Current**: to assess.

- <a id="CAP-167"></a>**[CAP-167: schemas refined by other schemas](CAP-167.md)** · proposed · An object or container schema refines another through `Schemas.Refines`, inheriting its members and narrowing them where validation confirms it. *Implements* [FEA-020: refinable models](../features/FEA-020.md). *Relates to* [CAP-034: schemas specialized by classifier intersection and union](CAP-034.md).
  - **Current**: met in mbse-schemas 0.26.4 (checked in the code at 0.26.4: `Schemas.Refines`).
- <a id="CAP-251"></a>**[CAP-251: values of a refinement held where what it refines is declared](CAP-251.md)** · proposed · A property, a container's element, a union's branch or a restricted value of any schema declaring a value object schema holds a value of any refinement of it, written with its own schema named (`$schema`) and read back as it, never guessed. *Implements* [FEA-020: refinable models](../features/FEA-020.md). *Relates to* [CAP-167: schemas refined by other schemas](CAP-167.md), [CAP-153: unions and intersections of named branches and parts](CAP-153.md).
  - **Current**: met in mbse-schemas 0.26.10 (checked in the code of both languages at 0.26.10: `Proxies._refines`, `Plain`'s `$schema`; SCH-27, SCH-28, ANY-08).
- <a id="CAP-256"></a>**[CAP-256: a value object builder's schema relied on by type checkers](CAP-256.md)** · adopted · In
  TypeScript, code given a value object's builder can rely, as the type checker does, on the schema it builds never
  changing: the builder holds its schema `readonly` again, a refinement's value given to it placed in its owner rather
  than changing the builder's schema. *Implements* [FEA-020: refinable models](../features/FEA-020.md). *Relates to* [QUA-014: precise typing for bespoke and generated source code](../QUALITIES.md#QUA-014),
  [CAP-251: values of a refinement held where what it refines is declared](CAP-251.md).
  - **Current**: not met; tech debt (checked in mbse-schemas' main at 21db1ee).
### Patterns over data

mbse-patterns is started again from scratch at 0.10.0, as the user decided (2026-11-05, [its charter](https://github.com/pitaman71/mbse-patterns/blob/main/docs/proposals/rescope/README.md)):
sampling carried over, and distributions, as its own schemas, generators and characterizers written anew. Its
predicates, queries, constraints and validators are removed, mbse-schemas' `OfPattern`, specs and executor taking
their place ([CAP-150: predicates as data](CAP-150.md#decided)), and its transforms move to mbse-transforms
(Transforms, below). Release 0.9.1, which met the capabilities below, stays tagged.

- <a id="CAP-150"></a>**[CAP-150: predicates as data](CAP-150.md)** · proposed · A predicate, a named constraint over symbols and parameters, is built fluently, written and read as
  data, applied by reference, and checked when asked. *Implements* [FEA-023: patterns over data](../features/FEA-023.md). Numbered CAP-069 to CAP-071 in batch 2c by mistake; those IDs belong to the wire-format shorthands.
  - **Current**: met in mbse-patterns 0.9.1, on mbse-schemas 0.10.0 (0.1, 0.5, 0.6; the CON suites), whose predicates
    mbse-patterns 0.10.0 removes; in mbse-schemas' `OfPattern`, specs and executor, which take their place, to assess.
- <a id="CAP-151"></a>**[CAP-151: constraint evaluation within query interpretation](CAP-151.md)** · proposed · A predicate is a query: its matches among a store's data stream lazily, planned from the constraint's
  shape, and a store that answers queries natively answers them. *Implements* [FEA-023: patterns over data](../features/FEA-023.md). Numbered CAP-069 to CAP-071 in batch 2c by mistake; those IDs belong to the wire-format shorthands.
  - **Current**: met in mbse-patterns 0.9.1, on mbse-schemas 0.10.0 (0.1; the QRY suites), whose queries mbse-patterns
    0.10.0 removes; in mbse-schemas' `OfPattern`, specs and executor, which take their place, to assess.
- <a id="CAP-152"></a>**[CAP-152: relation constraint terms as mandatory, possible, or forbidden entry patterns](CAP-152.md)** · proposed · Whether a link is mandatory, possible or forbidden is a predicate: quantifiers over a
  store's extents, tests of an adjacency's entries, and weighted alternatives. *Implements* [FEA-023: patterns over data](../features/FEA-023.md). Numbered CAP-069 to CAP-071 in batch 2c by mistake; those IDs belong to the wire-format shorthands.
  - **Current**: met in mbse-patterns 0.9.1, on mbse-schemas 0.10.0 (0.2; the ALG suites), whose predicates
    mbse-patterns 0.10.0 removes; in mbse-schemas' `OfPattern`, specs and executor, which take their place, to assess.
- <a id="CAP-072"></a>**[CAP-072: distributions linked to patterns](CAP-072.md)** · proposed · Distributions linked to a pattern's variables say how its matches are distributed, by weighted alternatives and
  distributions of values, so that one pattern is validated, queried, sampled and generated from alike. *Implements* [FEA-023: patterns over data](../features/FEA-023.md).
  - **Current**: met in mbse-patterns 0.9.1, on mbse-schemas 0.10.0 (0.3, 0.4; the DST suites), whose code
    mbse-patterns 0.10.0 removes; not met there yet.
- <a id="CAP-073"></a>**[CAP-073: distributions fit from data](CAP-073.md)** · proposed · A characterizer reads a stream of objects and fits a distribution to them, in one pass and bounded
  memory, round-tripping with the generators. *Implements* [FEA-023: patterns over data](../features/FEA-023.md).
  - **Current**: not met.

### Transforms

Transforms leave mbse-patterns for a repository of their own, [mbse-transforms](https://github.com/pitaman71/mbse-transforms), as the user
decided ("yes transforms goes in its own repo"; [its charter](https://github.com/pitaman71/mbse-transforms/blob/main/docs/proposals/charter/README.md)). It is new, at 0.1.0,
and built after mbse-programs' port. Its first release is [CAP-074: transforms applied step by step](CAP-074.md) to
[CAP-076: reruns reuse decisions](CAP-076.md), on the transform model that the user decided
([CAP-074: transforms applied step by step](CAP-074.md#decided)): a transform is a prototype, a procedure (native code for the
time being) and a certificate, applied to up to three frames. Its precursor, mbse-patterns 0.9.1's `Transforms`, is its
design input, not code to port, and mbse-patterns 0.10.0 removes its code. [CAP-077: changes explained across runs](CAP-077.md) to [CAP-083: policies with guards and distributions](CAP-083.md), which the precursor did not meet, are
mbse-transforms' too, as the user agreed ("placements - agreed").

- <a id="CAP-074"></a>**[CAP-074: transforms applied step by step](CAP-074.md)** · proposed · A transform, a prototype, a procedure and a certificate, is applied by a
  session one transform per step to up to three frames (source, sync and target), a policy ranking the candidates and
  answering parameters, and every application certified. *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: not met in mbse-transforms yet.
- <a id="CAP-075"></a>**[CAP-075: steps linked to what they matched and wrote](CAP-075.md)** · proposed · Every application is certified: a history certificate records the
  sequence of transforms, a transform certificate records one application and its parameters, and a sub-certificate for
  each frame that the application took links that frame and the preceding transform on that pattern. *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: not met in mbse-transforms yet.
- <a id="CAP-076"></a>**[CAP-076: reruns reuse decisions](CAP-076.md)** · adopted · A rerun given an earlier history certificate reuses its transform certificates'
  parameters where the same transform applies to the same frame, reports the orphans, and diffs the histories; the history
  certificate records who decided each step's parameters. *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: not met in mbse-transforms yet.
- <a id="CAP-077"></a>**[CAP-077: changes explained across runs](CAP-077.md)** · proposed · A source diff names what changed in the model, and a target diff traces each change in the
  output to the model change or the answer that caused it. *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: not met in mbse-transforms yet; blocked: diffing stores in general is mbse-journals', which is planned.
- <a id="CAP-078"></a>**[CAP-078: incremental rebuild](CAP-078.md)** · proposed · A rerun after a model change reuses the work of every step whose reads did not change, by recorded reads,
  fingerprints and invalidation, with the same result as a run from scratch. *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: not met in mbse-transforms yet.
- <a id="CAP-079"></a>**[CAP-079: steps undone](CAP-079.md)** · proposed · A session takes back its last step exactly, every step's effect recorded as mutations with what they replaced. *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: not met in mbse-transforms yet.
- <a id="CAP-080"></a>**[CAP-080: invertible transforms](CAP-080.md)** · proposed · A transform declares its inverse, so that a target and its trace give back the source, and an edit of
  the output is carried back to the model or named as one no inverse can carry. *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: not met in mbse-transforms yet.
- <a id="CAP-081"></a>**[CAP-081: transforms composed into pipelines](CAP-081.md)** · proposed · Transforms compose as passes, one's after-symbols bound to the next one's before-symbols, a
  pipeline itself a transform. *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: not met in mbse-transforms yet.
- <a id="CAP-082"></a>**[CAP-082: completeness reported](CAP-082.md)** · proposed · A session reports every element no transform has rewritten that some transform could match. *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: not met in mbse-transforms yet.
- <a id="CAP-083"></a>**[CAP-083: policies with guards and distributions](CAP-083.md)** · adopted · A policy's clauses are guarded by patterns over the match (mbse-schemas' `OfPattern`), and weigh a parameter's values by
  a distribution over its domain, written as data. *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: not met in mbse-transforms yet.
- <a id="CAP-317"></a>**CAP-317: transforms targeting value objects** · proposed · A transform's prototype matches,
  and its application takes as an argument, a value object held within a reference object, such as a statement, a
  clause or a class member of a program's file, and not only the reference objects a pattern's symbols bind. Until it
  is met, transforms to and from program trees match whole files, as the user decided: "the restriction of pattern
  symbol bindings to reference objects means the granularity at which we can write transforms to/from AST is at the
  file level. This is acceptable temporarily and might streamline implementation a bit. We can open a future capability
  that allows transforms to target value objects." *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059). *Relates to*
  [CAP-074: transforms applied step by step](CAP-074.md).
  - **Current**: not met.

### Expressions as data

- <a id="CAP-339"></a>**CAP-339: input and output information is represented as layers in graph form** · proposed · A transform's input and output information is represented as layers in graph form, so that humans and agents stay in the
  loop with pattern transduction. As the user put it: "representing input and output information as layers in graph form". *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059).
  - **Current**: not met.
- <a id="CAP-340"></a>**CAP-340: intermediate information is represented as layers in graph form** · proposed · The intermediate information of a transform is represented as layers in graph form, so that humans and agents stay in the
  loop with pattern transduction. As the user put it: "representing intermediate information as layers in graph form". *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059).
  - **Current**: not met.
- <a id="CAP-341"></a>**CAP-341: operations on concurrent layer models run efficiently** · proposed · Operations on concurrent layer models run efficiently, so that humans and agents stay in the
  loop with pattern transduction. As the user put it: "efficient operations on concurrent layer models". *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059).
  - **Current**: not met.
- <a id="CAP-342"></a>**CAP-342: any algorithm is refactored into pattern-transduction steps** · proposed · Any algorithm can be refactored into pattern-transduction steps, so that humans and agents stay in the
  loop with pattern transduction. As the user put it: "refactoring any algorithm into pattern-transduction steps". *Implements* [FEA-059: transforms of models, applied step by step and certified](../features/README.md#FEA-059).
  - **Current**: not met.
- <a id="CAP-095"></a>**[CAP-095: Basic terms as data](CAP-095.md)** · proposed · Constraints are written as terms of Basic's core vocabulary, total and pure so that any is also a
  constraint, and are validated, stored, serialized and compared as any value of their schemas. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current** (main, v0.5.4): met.
- <a id="CAP-106"></a>**[CAP-106: expressions evaluated three-valued](CAP-106.md)** · proposed · An expression is evaluated in three-valued
  logic (Kleene's): an absent property is unknown, nothing is coerced, and everything but a reference object compares
  deeply. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current** (main, v0.5.4): met.
- <a id="CAP-096"></a>**[CAP-096: collections in expressions](CAP-096.md)** · proposed · Expressions read lists and an object's entries as collections, quantify over their items, and
  compare them deeply. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current** (main, v0.5.4): met.
- <a id="CAP-097"></a>**[CAP-097: value domains of published standards](CAP-097.md)** · proposed · A value's domain names a published standard (IEEE 754, IEEE 1164, two's complement integers),
  with exact-then-rounded arithmetic, bitwise operations and explicit conversions. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: not met (checked on mbse-expressions' branch `release-0.9.0` at 6b7fe2f, its main c57882b with the
    version bumped and the records drained: both gates at 100% in both languages): every dialect's domains but LaTeX's
    are stored data, of the standards' own dialects' kinds or their language's, and no domain is code; but no Patterns
    term has a domain, and its conversions are [CAP-232: domains inferred for terms](CAP-232.md)'s.
- <a id="CAP-180"></a>**[CAP-180: ISO/IEC 11404 datatypes replace the Basic expression dialect](CAP-180.md)** · proposed · The
  general-purpose datatypes of ISO/IEC 11404 replace the Basic expression dialect, their operations modeled, not
  coded. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: not met (checked at mbse-expressions' main c57882b): the ISO/IEC 11404 dialect holds 11404's kinds
    and Basic's datatypes, but Patterns' terms and operations are not replaced, and 11404's operations not modeled.
- <a id="CAP-203"></a>**[CAP-203: evaluators delegating to per-language libraries](CAP-203.md)** · proposed · An expression evaluator may delegate to a library of its language, perhaps in a sub-repository. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: not met.
- <a id="CAP-098"></a>**[CAP-098: dialects over one framework](CAP-098.md)** · proposed · Expression languages are dialects of one framework, which validates, infers, evaluates and
  translates any of them from its kinds' roles, a dialect extending another. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: met (checked on mbse-expressions' branch `release-0.9.0` at 6b7fe2f, its main c57882b with the version
    bumped and the records drained: both gates at 100% in both languages); and in 0.10.0 (checked on mbse-expressions'
    branch `release-0.10.0` at 17d8572, on mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on
    Node 22, 24 and 26; the corpora byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-099"></a>**[CAP-099: partial evaluation](CAP-099.md)** · proposed · An expression is reduced over the variables given, to a residual that agrees with it wherever it evaluates. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current** (main, v0.5.4): met.
- <a id="CAP-295"></a>**[CAP-295: simplification of single-dialect expressions with literal leaves](CAP-295.md)**
  · proposed · An expression of one dialect whose leaf terms are all literals is simplified by its dialect, by its
  language's own semantics, to a closed constructor expression at the root
  ([VOC-034: closed constructor expression](../VOCABULARY.md#VOC-034)), which is its evaluation. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Applies*
  [PRI-046: simplification, not evaluation](../PRINCIPLES.md#PRI-046). *Relates to* [CAP-099: partial evaluation](CAP-099.md), [CAP-106: expressions evaluated three-valued](CAP-106.md).
  - **Current**: The capability is met. The check ran on mbse-expressions' branch `cap295` at commit 179d0c0, whose code
    mbse-expressions' main holds at commit eb8516d. Both coverage gates reached 100% in both languages, and TypeScript's
    gate passed on Node 22, 24 and 26. The conformance corpora were byte-identical, and every tutorial, re-executed,
    gave its committed outputs ([As built](CAP-295.md#as-built-mbse-expressions)).
- <a id="CAP-296"></a>**[CAP-296: simplification over literals, variables and parameters](CAP-296.md)** ·
  proposed · An expression of one dialect whose leaf terms mix literals, arguments or variables, and parameters is
  simplified by its dialect, each known leaf substituted and each closed subterm folded. *Implements*
  [FEA-024: expressions as data](../features/FEA-024.md). *Applies* [PRI-046: simplification, not evaluation](../PRINCIPLES.md#PRI-046). *Relates to* [CAP-099: partial evaluation](CAP-099.md),
  [CAP-313: parameter references valid where their parameters are assigned or bound](#CAP-313), [CAP-319: contexts as schema data](#CAP-319), [CAP-114: parameter bindings are substituted and checked](CAP-114.md).
  - **Current**: met in mbse-expressions 0.15.1 (checked in its main at 46383ea: EVL-08, PAR-05, PYS-20, TSS-11,
    CCS-17 and SVS-19 pass in both languages, at 100% coverage, on Node 22, 24 and 26).
- <a id="CAP-297"></a>**[CAP-297: simplification in every binding state](CAP-297.md)** · proposed · An expression
  of one dialect is simplified fully bound (to a literal), partially bound (to a residual of the same dialect) and fully
  unbound (to itself, or simpler), alike. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Applies*
  [PRI-046: simplification, not evaluation](../PRINCIPLES.md#PRI-046). *Relates to* [CAP-099: partial evaluation](CAP-099.md), [CAP-106: expressions evaluated three-valued](CAP-106.md).
  - **Current**: The capability is met. The check ran on mbse-expressions' main branch at commit 1c4be74, after #54
    merged. Both coverage gates reached 100% in both languages, and TypeScript's gate passed on Node 22, 24 and 26. The
    conformance corpora were byte-identical, and every tutorial, re-executed, gave its committed outputs. The suites
    PAR, PYS, TSS, CCS and SVS test the three binding states. Since #54, a subterm that the language may never evaluate
    stays in the residual instead of raising an error ([As built](CAP-297.md#as-built-mbse-expressions)).
- <a id="CAP-298"></a>**[CAP-298: simplification over type parameters](CAP-298.md)** · proposed · An expression
  that involves type parameters, but no type algebra, is simplified, a bound type parameter substituted as any parameter
  is. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Applies* [PRI-046: simplification, not evaluation](../PRINCIPLES.md#PRI-046). *Relates to*
  [CAP-296: simplification over literals, variables and parameters](CAP-296.md), [CAP-319: contexts as schema data](#CAP-319), [CAP-114: parameter bindings are substituted and checked](CAP-114.md).
  - **Current**: met in mbse-expressions 0.15.1 (checked in its main at 46383ea: CCS-18, SVS-20 and PYS-21 pass in
    both languages, at 100% coverage, on Node 22, 24 and 26).
- <a id="CAP-299"></a>**[CAP-299: simplification across a sub-dialect](CAP-299.md)** · adopted · An expression
  that involves a sub-dialect (a host reading its sublanguage's terms: a cast's type, a `randomize() with` constraint, a
  preprocessor condition) is simplified, each part by its own dialect. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  *Applies* [PRI-046: simplification, not evaluation](../PRINCIPLES.md#PRI-046). *Relates to* [CAP-098: dialects over one framework](CAP-098.md).
  - **Current**: not met; in plan, as the user decided (2026-11-13).
- <a id="CAP-300"></a>**[CAP-300: simplification over type algebra](README.md#CAP-300)** · proposed · An expression that
  involves type algebra (types computed from types) is simplified. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  *Applies* [PRI-046: simplification, not evaluation](../PRINCIPLES.md#PRI-046). *Relates to* [CAP-298: simplification over type parameters](#CAP-298).
  - **Current**: not met; deferred, as the user decided (2026-11-13).
- <a id="CAP-301"></a>**[CAP-301: simplification delegated to a surrogate dialect](CAP-301.md)** · adopted · An
  expression containing terms whose evaluation delegates to a surrogate dialect (a lowering into the standard dialects,
  or a language's own runtime) is simplified through it. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Applies*
  [PRI-046: simplification, not evaluation](../PRINCIPLES.md#PRI-046). *Relates to* [CAP-203: evaluators delegating to per-language libraries](CAP-203.md), [CAP-180: ISO/IEC 11404 datatypes replace the Basic expression dialect](CAP-180.md).
  - **Current**: not met; deferred, as the user decided (2026-11-13).
- <a id="CAP-302"></a>**[CAP-302: simplification of expressions with statements](README.md#CAP-302)** · proposed · An
  expression that involves statements (a function's or a lambda's block, a statement expression) is simplified.
  *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Applies* [PRI-046: simplification, not evaluation](../PRINCIPLES.md#PRI-046).
  - **Current**: not met; deferred, as the user decided (2026-11-13).
- <a id="CAP-305"></a>**[CAP-305: simplification's options, chosen up front](CAP-305.md)** · proposed · Where a
  dialect's simplification could follow either of two defensible behaviors, the caller chooses one before simplifying,
  as a parameter of the scope, with a default for each. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Applies*
  [PRI-014: every ambiguity a decision](../PRINCIPLES.md#PRI-014), [PRI-042: optionality kept](../PRINCIPLES.md#PRI-042), [PRI-046: simplification, not evaluation](../PRINCIPLES.md#PRI-046). *Relates to*
  [CAP-295: simplification of single-dialect expressions with literal leaves](CAP-295.md).
  - **Current**: The capability is met. The check ran on mbse-expressions' branch `cap305` at commit e173bec, whose code
    mbse-expressions' main holds at commit f295fc2. Both coverage gates reached 100% in both languages, and TypeScript's
    gate passed on Node 22, 24 and 26. The conformance corpora were byte-identical, and every tutorial, re-executed,
    gave its committed outputs ([As built](CAP-305.md#as-built-mbse-expressions)).
- <a id="CAP-100"></a>**[CAP-100: six languages' expression dialects](CAP-100.md)** · proposed · Python's, MATLAB's, Excel's, LaTeX's, C and C++'s and SystemVerilog's expressions are
  dialects, each with its own kinds, values, evaluation, source text and scope. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: met (checked on mbse-expressions' branch `release-0.9.0` at 6b7fe2f, its main c57882b with the version
    bumped and the records drained: both gates at 100% in both languages); and in 0.10.0 (checked on mbse-expressions'
    branch `release-0.10.0` at 17d8572, on mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on
    Node 22, 24 and 26; the corpora byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-101"></a>**[CAP-101: translation between dialects](CAP-101.md)** · proposed · Each pair of dialects translates both ways by declared rules, round-tripping what both can write, and
  agreeing with a translation through a third. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current** (main, v0.5.4): met.
- <a id="CAP-102"></a>**[CAP-102: collections translated to LaTeX and C and C++](CAP-102.md)** · proposed · Collections translate to LaTeX and C and C++, and directly between
  SystemVerilog and the other dialects. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: not met.
- <a id="CAP-103"></a>**[CAP-103: SystemVerilog's other operations translated](CAP-103.md)** · proposed · `has`, the logical `>>` and the 4-state comparisons translate between
  Basic and SystemVerilog. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: not met.
- <a id="CAP-235"></a>**[CAP-235: `has` translated to C++](CAP-235.md)** · adopted · A term asking whether a value holds
  a property translates to C++, where an optional property is a `std::optional` member: `has(x, name)` is
  `x.name.has_value()`. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Relates to* [CAP-230: the C++ expression dialect](CAP-230.md).
  - **Current**: not met.
- <a id="CAP-236"></a>**[CAP-236: `has` translated to C](CAP-236.md)** · adopted · A term asking whether a value holds a
  property translates to C, by whatever representation of an optional property code generation for C picks.
  *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Relates to* [CAP-229: the C expression dialect](CAP-229.md), [FEA-022: code generation](../features/README.md#FEA-022).
  - **Current**: not met; blocked on that representation.
- <a id="CAP-104"></a>**[CAP-104: typed values translated beyond C and SystemVerilog](CAP-104.md)** · proposed · Conversions and typed values translate to Python, MATLAB, Excel and LaTeX. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: not met.
- <a id="CAP-105"></a>**[CAP-105: Excel ranges and structured references](CAP-105.md)** · proposed · Excel's ranges (`A1:B3`) and structured references (`Table1[@age]`) are
  modeled, as array values. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: not met.
- <a id="CAP-226"></a>**[CAP-226: complete expression dialects](CAP-226.md)** · proposed · A dialect per language and major
  version covers its language's whole expression syntax, mbse-programs' kinds in its own `Expression`, printed here and
  parsed by mbse-programs. *Implements* [FEA-024: expressions as data](../features/FEA-024.md), [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current**: met in mbse-expressions 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on
    mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora
    byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-227"></a>**[CAP-227: the Python3 expression dialect](CAP-227.md)** · proposed · `Python3` covers every
  expression of Python 3. *Implements* [FEA-024: expressions as data](../features/FEA-024.md), [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current**: met in mbse-expressions 0.8.0 (checked in its main at 7d85127: PR #16, both gates at 100% in both
    languages, DIA-19 and DIA-20 among them; and at v0.8.0, ff7c762, both gates at 100% in both languages); and in 0.9.0
    (checked on mbse-expressions' branch `release-0.9.0` at 6b7fe2f, its main c57882b with the version bumped and the
    records drained: both gates at 100% in both languages); and in 0.10.0 (checked on mbse-expressions' branch
    `release-0.10.0` at 17d8572, on mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22,
    24 and 26; the corpora byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-228"></a>**[CAP-228: the TypeScript5 expression dialect](CAP-228.md)** · proposed · `TypeScript5` covers every
  expression of TypeScript 5, with its types, patterns and JSX. *Implements* [FEA-024: expressions as data](../features/FEA-024.md), [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current**: met in mbse-expressions 0.8.0 (checked in its main at 8804e1e: PR #18, both gates at 100% in both
    languages, DIA-21 to DIA-23 among them; and at v0.8.0, ff7c762, both gates at 100% in both languages); and in 0.9.0
    (checked on mbse-expressions' branch `release-0.9.0` at 6b7fe2f, its main c57882b with the version bumped and the
    records drained: both gates at 100% in both languages); and in 0.10.0 (checked on mbse-expressions' branch
    `release-0.10.0` at 17d8572, on mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22,
    24 and 26; the corpora byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-229"></a>**[CAP-229: the C expression dialect](CAP-229.md)** · proposed · `C` covers every expression of C11
  to C23. *Implements* [FEA-024: expressions as data](../features/FEA-024.md), [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current**: met in mbse-expressions 0.8.0 (checked at v0.8.0, ff7c762: PRs #19 and #23, both gates at 100% in both
    languages, DIA-11, DIA-12 and DIA-24 to DIA-26 among them); and in 0.9.0 (checked on mbse-expressions' branch
    `release-0.9.0` at 6b7fe2f, its main c57882b with the version bumped and the records drained: both gates at 100% in
    both languages); and in 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on mbse-schemas
    0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora byte-identical; every
    tutorial re-executed, its outputs identical).
- <a id="CAP-230"></a>**[CAP-230: the C++ expression dialect](CAP-230.md)** · proposed · `Cpp` covers every expression of
  C++17 to C++23. *Implements* [FEA-024: expressions as data](../features/FEA-024.md), [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current**: met in mbse-expressions 0.8.0 (checked at v0.8.0, ff7c762: PRs #19 and #23, both gates at 100% in both
    languages, DIA-24 to DIA-26 among them); and in 0.9.0 (checked on mbse-expressions' branch `release-0.9.0` at
    6b7fe2f, its main c57882b with the version bumped and the records drained: both gates at 100% in both languages);
    and in 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on mbse-schemas 0.26.10: both gates
    at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora byte-identical; every tutorial re-executed,
    its outputs identical).
- <a id="CAP-231"></a>**[CAP-231: the SystemVerilog expression dialect, complete](CAP-231.md)** · proposed ·
  `SystemVerilog` covers every expression of IEEE 1800-2023, Verilog its subset. *Implements* [FEA-024: expressions as data](../features/FEA-024.md), [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current**: met in mbse-expressions 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on
    mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora
    byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-232"></a>**[CAP-232: domains inferred for terms](CAP-232.md)** · proposed · Each term's domain is inferred,
  so that evaluation and translation work in widths, formats, enums and conversions. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  *Relates to* [CAP-097: value domains of published standards](CAP-097.md).
  - **Current**: not met (checked at mbse-expressions' main c57882b): a term carries no domain; the domains it would
    be inferred from are stored since 0.9.0.
- <a id="CAP-233"></a>**[CAP-233: literals of any value](CAP-233.md)** · proposed · A literal holds any value its `OfAny`
  can, scalars, containers and value objects; what has no schema is a dialect's constant kind. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: met in mbse-expressions 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on
    mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora
    byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-336"></a>**CAP-336: a Python string's named escape read without a store** · proposed · mbse-expressions'
  Python3 dialect gives, as part of its public API, the reading of a string's `\N{...}` escape by Unicode's character
  names, which its simplifier reads today only while simplifying a term held in a store, so that a parser holding no
  store reads such an escape as Python does, in Python and TypeScript. It removes the one difference that mbse-programs'
  Python 3 parser lists as blocked on a sibling (its P3PRS-03). *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Relates to*
  [CAP-233: literals of any value](CAP-233.md).
  - **Current**: not met. The names table is private to mbse-expressions' Python3 simplifier (mbse-expressions main at
    5f965d8).
- <a id="CAP-267"></a>**[CAP-267: C and C++ terms read under the ABI their holder names](CAP-267.md)** · proposed · A C
  or C++ term reads the types its standard leaves to the implementation from the ABI dialect its holder names, each
  psABI a dialect of its own holding those types as stored domains. *Implements* [FEA-024: expressions as data](../features/FEA-024.md).
  *Relates to* [CAP-229: the C expression dialect](CAP-229.md), [CAP-230: the C++ expression dialect](CAP-230.md),
  [PRI-042: optionality kept](../PRINCIPLES.md#PRI-042).
  - **Current**: met in mbse-expressions 0.9.0 (checked on mbse-expressions' branch `release-0.9.0` at 6b7fe2f, its main
    c57882b with the version bumped and the records drained: both gates at 100% in both languages, DOM-19 among them);
    and in 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on mbse-schemas 0.26.10: both gates
    at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora byte-identical; every tutorial re-executed,
    its outputs identical).
- <a id="CAP-307"></a>**CAP-307: layouts of bit-precise integers and `nullptr_t` stored by the ABI dialects** · proposed ·
  Each ABI dialect stores the size and the alignment of C's `_BitInt(N)` and of `nullptr_t`, as its psABI lays them
  out, so that `sizeof` and `alignof` of those types fold. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Relates to*
  [CAP-267: C and C++ terms read under the ABI their holder names](CAP-267.md), [CAP-295: simplification of single-dialect expressions with literal leaves](CAP-295.md).
  - **Current**: The capability is not met.
- <a id="CAP-268"></a>**[CAP-268: standards as tagged data](CAP-268.md)** · proposed · Each dialect covers the
  editions of its standards as data, each found by its body's designation or a common name, and records the kinds each
  has. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Relates to* [CAP-226: complete expression dialects](CAP-226.md),
  [PRI-012: model published standards](../PRINCIPLES.md#PRI-012).
  - **Current**: met in mbse-expressions 0.9.0 (checked on mbse-expressions' branch `release-0.9.0` at 6b7fe2f, its main
    c57882b with the version bumped and the records drained: both gates at 100% in both languages, FRM-13 among them);
    and in 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on mbse-schemas 0.26.10: both gates
    at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora byte-identical; every tutorial re-executed,
    its outputs identical).
- <a id="CAP-276"></a>**[CAP-276: Python's type expressions and match patterns as data](CAP-276.md)** · proposed · Python's
  type annotations, type parameters and `match` patterns are expressions of dialects of their own, `Python Types` and
  `Python Patterns`, each validated, stored, printed and read with Python3's. *Implements* [FEA-024: expressions as data](../features/FEA-024.md),
  [FEA-008: expressive program models](../features/FEA-008.md). *Relates to* [CAP-227: the Python3 expression dialect](CAP-227.md).
  - **Current**: met in mbse-expressions 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on
    mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora
    byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-277"></a>**[CAP-277: TypeScript's types and destructuring patterns as data](CAP-277.md)** · proposed ·
  TypeScript's types and destructuring patterns are expressions of dialects of their own, `TypeScript Types` and
  `TypeScript Patterns`, each validated, stored, printed and read with TypeScript5's. *Implements* [FEA-024: expressions as data](../features/FEA-024.md),
  [FEA-008: expressive program models](../features/FEA-008.md). *Relates to* [CAP-228: the TypeScript5 expression dialect](CAP-228.md).
  - **Current**: met in mbse-expressions 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on
    mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora
    byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-278"></a>**[CAP-278: C's and C++'s type names and preprocessor directives as data](CAP-278.md)** · proposed ·
  C's and C++'s type names, an enumeration's enumerators among them, and their preprocessing directives are expressions
  of dialects of their own, `C Types`, `Cpp Types` and `C Preprocessor`, each validated, stored, printed and read with
  C's and C++'s. *Implements* [FEA-024: expressions as data](../features/FEA-024.md), [FEA-008: expressive program models](../features/FEA-008.md).
  *Relates to* [CAP-229: the C expression dialect](CAP-229.md), [CAP-230: the C++ expression dialect](CAP-230.md).
  - **Current**: met in mbse-expressions 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on
    mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora
    byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-279"></a>**[CAP-279: names an expression binds found alike in every language](CAP-279.md)** · proposed · Every
  kind of expression that binds names, in every dialect, is a variation of `let`, so that what it binds, from what and
  where is read alike in every language. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Relates to*
  [CAP-098: dialects over one framework](CAP-098.md).
  - **Current**: met in mbse-expressions 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on
    mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora
    byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-281"></a>**[CAP-281: Python's, ECMAScript's and C++'s regular expressions as data](CAP-281.md)** · proposed ·
  The regular expressions each language's standard defines, Python's `re`, ECMA-262's and C++'s `std::regex`
  ECMAScript grammar, are expressions of dialects of their own, `Python RegExp`, `TypeScript RegExp` and `Cpp RegExp`, each
  validated, stored, printed and read with its family's. *Implements* [FEA-024: expressions as data](../features/FEA-024.md),
  [FEA-008: expressive program models](../features/FEA-008.md). *Relates to* [CAP-226: complete expression dialects](CAP-226.md).
  - **Current**: met in mbse-expressions 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on
    mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora
    byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-294"></a>**[CAP-294: POSIX's regular expressions as data](CAP-294.md)** · proposed · POSIX's basic and extended regular expressions (IEEE Std
  1003.1, XBD 9) are expressions of dialects of their own, `POSIX BRE` and `POSIX ERE`, each with grep's list of
  patterns and awk's EREs printed with its escapes, validated, stored, printed, and read by a C++ regex whose flags name
  a POSIX grammar. *Implements* [FEA-024: expressions as data](../features/FEA-024.md), [FEA-008: expressive program models](../features/FEA-008.md). *Relates to*
  [CAP-281: Python's, ECMAScript's and C++'s regular expressions as data](CAP-281.md), [CAP-267: C and C++ terms read under the ABI their holder names](CAP-267.md), [CAP-268: standards as tagged data](CAP-268.md), [CAP-226: complete expression dialects](CAP-226.md).
  - **Current**: met in mbse-expressions 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on
    mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora
    byte-identical; every tutorial re-executed, its outputs identical).
- <a id="CAP-255"></a>**[CAP-255: type checkers catch mistakes in code that builds expressions](CAP-255.md)** · adopted · A type checker
  catches a wrong kind, property or argument in code that installs, defines or writes expressions, as it does in other
  typed code: mbse-expressions' installs, defines, writers and conformance corpus are typed, through typed bindings for
  mbse-schemas' builder proxies, rather than built through `any` callbacks and untyped transactions. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Relates to*
  [QUA-014: precise typing for bespoke and generated source code](../QUALITIES.md#QUA-014), [PRI-015: concrete references are programmatic](../PRINCIPLES.md#PRI-015).
  - **Current**: not met; tech debt (checked in mbse-expressions' main at 3711f8a).
- <a id="CAP-258"></a>**[CAP-258: expressions validated in time proportional to their size](CAP-258.md)** · adopted · Validating
  an expression takes time in proportion to its size, not to its size times its dialect's operations: validation reads
  a dialect's stored operations, and their arities, once per store for one run, not again for every call node. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Relates to* [CAP-098: dialects over one framework](CAP-098.md).
  - **Current**: not met; tech debt (checked in mbse-expressions' main at 3711f8a).
- <a id="CAP-259"></a>**[CAP-259: domain inference replaced without changing evaluation](CAP-259.md)** · adopted ·
  Domain inference ([CAP-232: domains inferred for terms](CAP-232.md)) replaces today's code without changing how
  TypeScript evaluates: its Patterns evaluator and partial evaluator check a native type of their own, as Python's do,
  rather than calling inference's code. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Relates to*
  [CAP-232: domains inferred for terms](CAP-232.md).
  - **Current**: not met; tech debt (checked in mbse-expressions' main at 3711f8a).
- <a id="CAP-260"></a>**[CAP-260: dialects extending Patterns checked by their own operations](CAP-260.md)** · adopted · A
  dialect that extends Patterns has its calls checked against the operations it defines, not Patterns': validation
  finds the calling dialect's singleton rather than Patterns' by a fixed object reference. *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Relates to* [CAP-098: dialects over one framework](CAP-098.md).
  - **Current**: not met; tech debt (checked in mbse-expressions' main at 3711f8a).

- <a id="CAP-353"></a>**CAP-353: every operation on expressions reads state through symbols and a context** · proposed ·
  Each fundamental operation on expressions (validation, simplification, partial and full evaluation among its cases,
  comparison, printing and parsing) reads the state it needs through the expression's symbols and the context it is
  given ([CAP-319: contexts as schema data](#CAP-319)), and through nothing else, so that it runs alike whether that state came from a store's
  transaction, a follow or in-memory copies. As the user decided, CAP-329's rule for mbse-expressions was "misstated
  and an unnecessary special case": "Any of these operations reads state through symbols and context."
  *Implements* [FEA-024: expressions as data](../features/FEA-024.md). *Replaces* [CAP-329: mbse-expressions reads within a transaction or through a follow](#CAP-329). *Relates to*
  [CAP-313: parameter references valid where their parameters are assigned or bound](CAP-313.md), [PRI-046: simplification, not evaluation](../PRINCIPLES.md#PRI-046), [PRI-049: static code works first, then decoupled code](../PRINCIPLES.md#PRI-049).
  - **Current**: to assess in mbse-expressions.

### Serialization behavior conventions in schema

- <a id="CAP-107"></a>**[CAP-107: one visitor protocol reads and writes data](CAP-107.md)** · adopted · Code reads and
  writes a value of any schema through one protocol per kind, `Visitors.OfX`, its read-only view `Readers.OfX` and their
  shorthands, the visitor's mode deciding whether a write takes effect. *Implements* [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md).
  *Applies* [PRI-004: visitor protocols are the preferred way to access schema-governed data](../PRINCIPLES.md#PRI-004).
  - **Current**: met in mbse-schemas 0.26.3.
- <a id="CAP-346"></a>**[CAP-346: a visitor skips an access that its mode does not permit](CAP-346.md)** · proposed · A visitor of
  mbse-schemas silently skips a read or a write that its mode does not permit, a write in read-only mode among them,
  in place of raising, as [PRI-004: visitor protocols are the preferred way to access schema-governed data](../PRINCIPLES.md#PRI-004) has it, in Python and TypeScript.
  *Implements* [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md) and [PRI-004: visitor protocols are the preferred way to access schema-governed data](../PRINCIPLES.md#PRI-004).
  *Relates to* [CAP-107: one visitor protocol reads and writes data](CAP-107.md).
  - **Current**: met in mbse-schemas 0.50.0 (checked on its branch `CAP-346` at 6b54e48: both suites pass at 100%
    coverage, and the conformance corpora are unchanged).
- <a id="CAP-332"></a>**CAP-332: a list given to a value of any schema is kept** · proposed · A value whose schema is any
  schema, given a host list through its builder, holds that list as a container, or is refused by name, and never holds
  nothing in its place, in mbse-schemas, in Python and TypeScript. It fixes what [CAP-107: one visitor protocol reads and writes data](CAP-107.md) and
  [PRI-002: any schemas preserve source data, don't lose it](../PRINCIPLES.md#PRI-002) ask of a builder. *Implements* [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md).
  - **Current**: met in mbse-schemas 0.46.0 (merged into its main as b6e2903: ANY-09 and both suites pass in both languages
    at 100% coverage).
- <a id="CAP-333"></a>**CAP-333: any value built-in serialization writes, it reads** · proposed · The plain form's reader
  reads a standalone value of any schema that its writer writes, a schema with no registered name among them, so that
  built-in serialization reads back everything it writes, in mbse-schemas, in Python and TypeScript. It fixes what
  [CAP-107: one visitor protocol reads and writes data](CAP-107.md) asks of the plain form's reader. *Implements* [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md) and [PRI-018: no model needs code to read or write](../PRINCIPLES.md#PRI-018).
  - **Current**: met in mbse-schemas 0.46.0 (merged into its main as b6e2903: PLN-20 and both suites pass in both languages
    at 100% coverage).
- <a id="CAP-153"></a>**[CAP-153: unions and intersections of named branches and parts](CAP-153.md)** · adopted · A union holds exactly one of its named branches and an intersection every one of its named parts, written unpacked, by name, and read flat where the schema says so. *Implements* [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md).
  - **Current**: met in mbse-schemas 0.26.4 (checked in the code at 0.26.4: `HasBranch`, `HasPart`, flat unions and intersections, unique names).
- <a id="CAP-155"></a>**[CAP-155: `unique` clauses on relation schemas govern relation cardinality](CAP-155.md)** · proposed · A relation links two or more reference objects by named links, and its `unique` clauses decide whether its entries are a set or a list and what keys them from each end. *Implements* [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md). *Relates to* [FEA-034: analytic behavior conventions in schema](../features/FEA-034.md).
  - **Current**: met in mbse-schemas 0.26.4 (checked in the code at 0.26.4: equal entries elided in a set, an adjacency's `at` and `project`).
- <a id="CAP-157"></a>**[CAP-157: values of any schema, restricted or not](CAP-157.md)** · proposed · An `OfAny` holds a value of any schema, or of the schemas its builder selects, refusing any other when written and read. *Implements* [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md).
  - **Current**: met in mbse-schemas 0.26.4 (checked in the code at 0.26.4: `Schemas.OfAny.Value`, the refusal of another host type).
- <a id="CAP-168"></a>**[CAP-168: containers by an index neither ordered nor hashable read back](CAP-168.md)** · proposed · A container whose index is neither ordered nor hashable is read back from a snapshot. *Implements* [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md).
  - **Current**: not met (checked in the code: reading one is refused, "not read from snapshots yet").
- <a id="CAP-257"></a>**[CAP-257: Python type checkers see an object's members as its schema types them](CAP-257.md)** · adopted · In Python, a
  type checker sees each member read through an object's reader, `Readers.OfObject`, as the type its schema declares,
  not `Any`, and catches its misuse. *Implements*
  [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md). *Relates to* [QUA-014: precise typing for bespoke and generated source code](../QUALITIES.md#QUA-014), [CAP-107: one visitor protocol reads and writes data](CAP-107.md).
  - **Current**: not met; tech debt (checked in mbse-schemas' main at 21db1ee).
- <a id="CAP-282"></a>**CAP-282: no model needs bespoke schema-aware code to read or write** · adopted · "No model should need bespoke schema-aware code to read or write. Use mbse-schemas built-in serialization support." All model data is governed by a schema, and every builder, visitor, reader and writer of it comes
  from mbse-schemas' proxies or from generated dataclasses, never a bespoke class: a judgement on how serialization
  abides, as the user put it (2026-11-12). *Implements* [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md) and
  [PRI-018: no model needs code to read or write](../PRINCIPLES.md#PRI-018). *Relates to*
  [PRI-044: schema-governed data, else private bespoke structures](../PRINCIPLES.md#PRI-044).
  - **Current**: to assess; not applied in mbse-expressions
    ([CAP-098: dialects over one framework](CAP-098.md#open-questions), Open questions).
- <a id="CAP-327"></a>**CAP-327: mutation expressions read with no bespoke schema-aware code** · proposed · mbse-schemas'
  interpreter reads a mutation expression, its terms, patterns and clauses, through the visitors of the `Mutations`
  schemas, so that mutation expressions, like any model, need no bespoke schema-aware code to read, in Python and
  TypeScript. It fixes what [CAP-282: no model needs bespoke schema-aware code to read or write](#CAP-282) asks of mbse-schemas' own interpreter. *Implements*
  [FEA-025: serialization behavior conventions in schema](../features/FEA-025.md) and [PRI-018: no model needs code to read or write](../PRINCIPLES.md#PRI-018).
  - **Current**: met in mbse-schemas 0.45.0 (checked at 26303ee, merged into its main as 808b08e: both suites pass in
    both languages at 100% coverage, the corpora unchanged). The interpreter still compares a spec's values with what
    an object holds by their plain form, and `InMemory` writes a value by decoding its plain form, each privately.

### Clean modeling separation between value objects and reference objects

- <a id="CAP-108"></a>**[CAP-108: relations as scalable containers](CAP-108.md)** · proposed · Values, value objects among
  them, are held in containers by an index of any schema, dense, sparse or by key, nesting, and belong to their one
  owner; reference objects are never held in containers, but linked by relations of two links or more, and identified.
  *Implements* [FEA-035: clean modeling separation between value objects and reference objects](../features/FEA-035.md).
  - **Current**: met in mbse-schemas 0.26.3; value and reference objects checked in the code at 0.26.4 (`.ref()`,
    `Proxies.owner_of`, validation's refusals).
- <a id="CAP-347"></a>**CAP-347: an edit through its owner replaces a value object** · proposed · An edit to a value
  object through its owner's builder replaces the value that the owner holds, as a change to a container property does,
  and mbse-schemas no longer merges the edit into the object held, in Python and TypeScript.
  *Implements* [FEA-035: clean modeling separation between value objects and reference objects](../features/FEA-035.md). *Relates to* [CAP-108: relations as scalable containers](CAP-108.md).
  - **Current**: not met. mbse-schemas builds an edit on a copy and merges it into the object held (`_merge` in
    `Proxies`); the cases EMB-02 and CNT-03 assert that the object is reused.
- <a id="CAP-205"></a>**[CAP-205: anonymous adjacencies, a link filled without storage on the object](CAP-205.md)** ·
  proposed · An object schema may declare an adjacency without naming it: the object may fill that link of the
  relation, checked by validation, with no member and nothing held on the object. *Implements*
  [FEA-035: clean modeling separation between value objects and reference objects](../features/FEA-035.md).
  - **Current**: met since before mbse-schemas 0.20.0, the first tag after it was built (checked in the code at 0.26.4).
- <a id="CAP-154"></a>**[CAP-154: value objects and reference objects](CAP-154.md)** · superseded by [CAP-108: relations as scalable containers](CAP-108.md) · An
  object schema describes reference objects, linked by relations and identified, or value objects, owned by one
  owner, nested and compared deeply. Merged into [CAP-108: relations as scalable containers](CAP-108.md), with its content.

### Serialization behavior consistent across bindings and generated source code

- <a id="CAP-159"></a>**[CAP-159: error handling during deserialization is consistent across Python3 and Typescript5 bindings](CAP-159.md)** · proposed · Every problem in decoded data raises one `DecodeError`, with a one-line reason and a location, identical in every binding but for a YAML parser's own syntax errors. *Implements* [FEA-036: serialization behavior is consistent across bindings and generated source code](../features/FEA-036.md). *Applies* [PRI-009: one error shape](../PRINCIPLES.md#PRI-009).
  - **Current**: met in mbse-schemas 0.26.4 (checked in the code at 0.26.4: `Errors.DecodeError` in both languages).

### Analytic behavior conventions in schema

- <a id="CAP-111"></a>**[CAP-111: equality and ordering defined by the schema](CAP-111.md)** · proposed · Values are
  compared, ordered and hashed by their schema, never by the host language's equality. *Implements*
  [FEA-034: analytic behavior conventions in schema](../features/FEA-034.md).
  - **Current**: met in mbse-schemas 0.26.3.
- <a id="CAP-147"></a>**[CAP-147: links validated against their schemas](CAP-147.md)** · proposed · Validation checks
  each linked object against the schema its link declares. *Implements* [FEA-034: analytic behavior conventions in schema](../features/FEA-034.md).
  - **Current**: not met.

- <a id="CAP-160"></a>**[CAP-160: data validated against its schema on request](CAP-160.md)** · proposed · Data is checked against its schema, with what is reachable from it, only when the caller asks, problems reported by path and what cannot be decided as unknown. *Implements* [FEA-034: analytic behavior conventions in schema](../features/FEA-034.md). *Applies* [PRI-007: three-valued checking on request](../PRINCIPLES.md#PRI-007).
  - **Current**: met in mbse-schemas 0.26.4 (checked in the code at 0.26.4: `Validators.Validate`, `Check`, `Reachable`).
- <a id="CAP-166"></a>**[CAP-166: constraints attached where they constrain](CAP-166.md)** · proposed · Constraints are attached to the parts of a model they constrain, and those attached to a model combine into one conjunction. *Implements* [FEA-034: analytic behavior conventions in schema](../features/FEA-034.md).
  - **Current**: not met: not designed (Open questions).
### Schemas as extensible data

- <a id="CAP-109"></a>**[CAP-109: schemas as linked objects in modules](CAP-109.md)** · adopted · Every schema object
  is a reference object of its kind's meta-schema, linked to the others by relations, built by builders that are
  visitors of it, and defined in nesting modules. *Implements* [FEA-031: schemas as extensible data](../features/FEA-031.md).
  - **Current**: met in mbse-schemas 0.26.3.
- <a id="CAP-116"></a>**[CAP-116: framework schemas extended, checked](CAP-116.md)** · adopted · Any transaction may
  add members to a schema the store was made holding, meta-schemas included, but not change or remove them, each store
  extending its own. *Implements* [FEA-031: schemas as extensible data](../features/FEA-031.md), [FEA-020: refinable models](../features/FEA-020.md).
  - **Current**: met in mbse-schemas 0.23.0.
- <a id="CAP-117"></a>**[CAP-117: extension adjacencies to any relation](CAP-117.md)** · proposed · An adjacency
  that schema extension adds may be to any relation, one with properties or more than two links included. *Implements*
  [FEA-031: schemas as extensible data](../features/FEA-031.md).
  - **Current**: not met.

- <a id="CAP-165"></a>**[CAP-165: snapshots read by a store lacking their extensions](CAP-165.md)** · proposed · A store reading a snapshot made with an extension it lacks ignores, and lists, each member whose meaning needs that extension. *Implements* [FEA-031: schemas as extensible data](../features/FEA-031.md).
  - **Current**: met in mbse-schemas 0.26.4 (checked in the code at 0.26.4: `ignored` in `Plain`, `JSON` and `YAML`).
- <a id="CAP-171"></a>**[CAP-171: parameters attached to every schema kind by extension](CAP-171.md)** · proposed · `Parametrics`, installed before
  use, extends every kind of schema with an adjacency to its set of parameters, which the core no longer declares, and
  a store lacking it reads their snapshots. *Implements* [FEA-031: schemas as extensible data](../features/FEA-031.md); *relates to*
  [FEA-033: model parameters](../features/FEA-033.md).
  - **Current**: met in mbse-schemas 0.24.0.
### Schema loading and wire alignment

- <a id="CAP-115"></a>**[CAP-115: schemas defined by idempotent installs](CAP-115.md)** · superseded by [CAP-348: schemas and other singletons built by fluent callbacks in global constructors](CAP-348.md) · Every schema is
  defined in a module-scope `install(txn)`, a transaction that upserts it, so that installing again writes nothing, and
  the framework defines its own schemas the same way. *Implements* [FEA-032: schema loading and wire alignment](../features/FEA-032.md).
  - **Current**: met in mbse-schemas 0.23.0.
- <a id="CAP-254"></a>**[CAP-254: an install's uid changed with its content](CAP-254.md)** · superseded by [CAP-348: schemas and other singletons built by fluent callbacks in global constructors](CAP-348.md) · When an install's
  content changes, what identifies it changes too, so that a store holding an earlier install is brought to the new
  one, or refused, never silently left behind. *Implements* [FEA-032: schema loading and wire alignment](../features/FEA-032.md).
  - **Current**: not met; tech debt, not yet in priority scope.
- <a id="CAP-110"></a>**[CAP-110: a store's schemas read as one module](CAP-110.md)** · proposed · A store's schemas are
  read as one hierarchical root module, each by its module-qualified name, which resolves or is refused. *Implements*
  [FEA-032: schema loading and wire alignment](../features/FEA-032.md).
  - **Current**: met in mbse-schemas 0.26.4, by schema objects' references from the root module `"."` and `References`,
    not by a `root_module()` method.

- <a id="CAP-156"></a>**[CAP-156: the five basic scalars with boundless domains](CAP-156.md)** · adopted · Every store holds the five basic scalars, `Schemas.OfBool` to `Schemas.OfBytes`, each mapped to each language's host type, and builds no other scalar schema. *Implements* [FEA-032: schema loading and wire alignment](../features/FEA-032.md).
  - **Current**: met since mbse-schemas 0.18.0 (checked in the code at 0.26.4: "a store builds no scalar schema").
- <a id="CAP-158"></a>**[CAP-158: values written as plain data, JSON and YAML](CAP-158.md)** · proposed · Any value is written as plain data, strict JSON or YAML 1.2, through a store that names its schemas, and read back, byte-identical in every implementation. *Implements* [FEA-032: schema loading and wire alignment](../features/FEA-032.md).
  - **Current**: met in mbse-schemas 0.26.4 (checked in the code at 0.26.4: `Plain`, `JSON`, `YAML` in both languages).
### Parametric schema templates

- <a id="CAP-292"></a>**CAP-292: a sequenced container declared by one template** · proposed · One schema declaration
  gives a model a sequenced container: its `Contains`, `Before`/`After`, `Precedes`/`Follows` and `First`/`Last`
  relations, cooperating, with the unique clauses that keep one first, one last and one immediate neighbour each way,
  in mbse-schemas, in Python and TypeScript. *Implements* [FEA-058: parametric schema templates](../features/FEA-058.md).
  - **Current**: not met.

### Model parameters

- <a id="CAP-112"></a>**[CAP-112: parameters modeled as schema data](CAP-112.md)** · proposed · A definition's
  parameters are declared through `Parametrics`, a module installed before use, which validates them. *Implements*
  [FEA-033: model parameters](../features/FEA-033.md).
  - **Current**: met in mbse-schemas 0.24.0.
- <a id="CAP-113"></a>**[CAP-113: parameters bound at their definitions](CAP-113.md)** · superseded by [CAP-314: parameters assigned or bound by the data objects their schema governs](#CAP-314) · A definition assigns
  each of its parameters a value or binds it to an object, through `Parametrics`' parameter assignments and parameter
  bindings. *Implements*
  [FEA-033: model parameters](../features/FEA-033.md).
  - **Current**: not met.
- <a id="CAP-114"></a>**[CAP-114: parameter bindings are substituted and checked](CAP-114.md)** · superseded by [CAP-313: parameter references valid where their parameters are assigned or bound](#CAP-313) · A parameter
  assignment or a parameter binding is substituted where its definition is used, and its value or object checked against
  the schema its parameter is for.
  *Implements* [FEA-033: model parameters](../features/FEA-033.md).
  - **Current**: not met.

- <a id="CAP-163"></a>**[CAP-163: parameters assigned, bound, applied and generated beyond mbse-schemas](CAP-163.md)** · superseded by [CAP-343: an expression's terms assign values to parameters, bind them to objects and apply definitions](#CAP-343), [CAP-344: a program's statements and definitions assign values to parameters, bind them to objects and refer to them](#CAP-344) and [CAP-345: a code generator writes each parameter as the target language's own construct](#CAP-345) · Parameters are assigned, bound, applied and generated in the repositories beyond mbse-schemas. *Implements* [FEA-033: model parameters](../features/FEA-033.md).
  - **Current**: not met.
- <a id="CAP-343"></a>**[CAP-343: an expression's terms assign values to parameters, bind them to objects and apply definitions](CAP-343.md)** · proposed · In mbse-expressions, an
  expression declares parameters, assigns values to them and binds them to objects, and an application applies a
  definition, and the simplifier and validation interpret its parameter assignments and parameter bindings by making a
  sub-context. *Implements*
  [FEA-033: model parameters](../features/FEA-033.md). *Replaces* [CAP-163: parameters assigned, bound, applied and generated beyond mbse-schemas](CAP-163.md), with CAP-344 and CAP-345.
  - **Current**: not met.
- <a id="CAP-344"></a>**[CAP-344: a program's statements and definitions assign values to parameters, bind them to objects and refer to them](CAP-344.md)** · proposed · In
  mbse-programs, a program's statements that assign values to a language's parameters or bind them are read as
  parameter assignments and parameter bindings, and its definitions resolve a parameter reference. *Implements*
  [FEA-033: model parameters](../features/FEA-033.md), [FEA-008: expressive program models](../features/FEA-008.md). *Replaces* [CAP-163: parameters assigned, bound, applied and generated beyond mbse-schemas](CAP-163.md), with CAP-343 and CAP-345.
  - **Current**: not met.
- <a id="CAP-345"></a>**[CAP-345: a code generator writes each parameter as the target language's own construct](CAP-345.md)** · proposed · A code generator writes a
  parametric schema with its parameters kept, each as the target language's own construct. *Implements*
  [FEA-033: model parameters](../features/FEA-033.md), [FEA-022: code generation](../features/README.md#FEA-022). *Replaces* [CAP-163: parameters assigned, bound, applied and generated beyond mbse-schemas](CAP-163.md), with CAP-343 and CAP-344.
  - **Current**: not met.
- <a id="CAP-181"></a>**[CAP-181: parameters wherever literals may appear](CAP-181.md)** · superseded by [CAP-313: parameter references valid where their parameters are assigned or bound](#CAP-313) · Anywhere a
  literal may appear, a parameter may appear in its place. *Implements* [FEA-033: model parameters](../features/FEA-033.md). *Relates to*
  [CAP-114: parameter bindings are substituted and checked](CAP-114.md).
  - **Current**: not met.
- <a id="CAP-311"></a>**CAP-311: references stabilized** · proposed · mbse-schemas' `References` defines
  `References.OfParameter` beside its other references; an object reference has one canonical identity, its written form,
  in one canonical form. *Implements* [FEA-033: model parameters](../features/FEA-033.md),
  [FEA-028: one Store interface, lazy by default](../features/FEA-028.md). *Relates to* [CAP-130: references to objects, entries and frames](CAP-130.md),
  [CAP-316: one written form for references](#CAP-316), [the parametrics proposal](../../proposals/PARAMETRICS.md).
  - **Current**: met in mbse-schemas 0.26.27 (checked in its main at 2c520f4: REF-11 and BLW-21 pass in both
    languages, at 100% coverage).
- <a id="CAP-316"></a>**[CAP-316: one written form for references](CAP-316.md)** · adopted · The plain form writes
  a reference to an object in one form, the plain form of `References.OfObject`, `{"path": P}`: bare where the schema
  that the reader expects at a node already says that the node holds a reference, and marked with its schema,
  `{"$schema": "References.OfObject", "path": P}`, where the reader could take it for a value of another schema. It
  replaces `$ref`, and a link's `ref` is named `reference`. A schema object's reference is an object reference from
  the singleton `"."`. The conformance corpora of mbse-schemas, mbse-rest, mbse-expressions and mbse-programs, the only
  data written in the forms it replaces, are regenerated. *Implements* [FEA-033: model parameters](../features/FEA-033.md). *Relates to*
  [CAP-311: references stabilized](#CAP-311), [CAP-312: a parameter reference in place of anything with a schema](#CAP-312), [the parametrics proposal](../../proposals/PARAMETRICS.md#the-wire-form).
  - **Current**: met in mbse-schemas 0.26.30 (PR #46, checked in its main at a61ac76, 0.47.0): no file but Markdown in
    mbse-schemas, mbse-rest, mbse-expressions or mbse-programs holds `$ref`; a link's property is `reference`; and each
    repository's corpora are regenerated in the one form, mbse-programs' by
    [CAP-330: mbse-programs' corpora in the one written form for references](#CAP-330). The `"ref"` keys left in
    mbse-expressions' regular-expression corpora are backreference terms, not links.
- <a id="CAP-330"></a>**CAP-330: mbse-programs' corpora in the one written form for references** · proposed ·
  mbse-programs' conformance corpora write each reference in the one form that
  [CAP-316: one written form for references](CAP-316.md) gives, so that every repository's corpora read alike. *Implements* [FEA-033: model parameters](../features/FEA-033.md).
  - **Current**: met in mbse-programs 0.7.0 (checked in its main at 38ec2b0, tag `v0.7.0`: no file under
    `conformance/` holds `$ref`; no key of its 14 JSON corpora is `$ref` or a link's `ref`; each of their 28 object
    references is a link's `reference` holding `{"path": P}`; and the Python and TypeScript corpora are
    byte-identical).
- <a id="CAP-312"></a>**[CAP-312: a parameter reference in place of anything with a schema](CAP-312.md)** · adopted ·
  Wherever mbse-schemas expects something of a schema, a parameter reference may stand in its place, the expected schema
  given by the context; it is read through `Visitors.OfAny.as_parameter()`, written marked, and a parameter given the
  wrong kind of thing is a validation error. The proxies, validation and the plain form apply that one rule, in both
  languages. *Implements* [FEA-033: model parameters](../features/FEA-033.md). *Relates to* [CAP-311: references stabilized](#CAP-311),
  [CAP-313: parameter references valid where their parameters are assigned or bound](#CAP-313), [the parametrics proposal](../../proposals/PARAMETRICS.md).
  - **Current**: met in mbse-schemas 0.27.2 (checked in its main at ebc23b6: REF-12 to REF-17 and CMP-14
    cases pass in both languages, at 100% coverage).
- <a id="CAP-313"></a>**[CAP-313: parameter references valid where their parameters are assigned or bound](CAP-313.md)** · adopted ·
  Validation takes a parameter context as an argument, and reports the parameter references in what it validates as
  invalid, partial and valid, or bound and valid. A dialect defines its own statements that assign or bind parameters,
  and its procedures interpret them, each making a sub-context. *Implements* [FEA-033: model parameters](../features/FEA-033.md). *Relates to*
  [CAP-312: a parameter reference in place of anything with a schema](#CAP-312), [CAP-114: parameter bindings are substituted and checked](CAP-114.md),
  [the parametrics proposal](../../proposals/PARAMETRICS.md).
  - **Current**: met in mbse-schemas 0.28.2 (checked in its main at a5f6c64: PAR-09 to PAR-12, REF-14 and REF-16
    pass in both languages, at 100% coverage).
- <a id="CAP-314"></a>**[CAP-314: parameters assigned or bound by the data objects their schema governs](CAP-314.md)** · superseded by [CAP-313: parameter references valid where their parameters are assigned or bound](#CAP-313) ·
  A schema may declare parameters, and a reference object that the schema governs may assign a value to any of them,
  through `Parametrics.AssignsValue`, or bind any of them to an object, through `Parametrics.BindsObject`, once
  `Parametrics.extend` has given the schema their named adjacencies; a parameter that the object leaves unassigned and
  unbound stays so. A value object assigns and binds differently. *Implements* [FEA-033: model parameters](../features/FEA-033.md). *Relates to* [CAP-313: parameter references valid where their parameters are assigned or bound](#CAP-313),
  [the parametrics proposal](../../proposals/PARAMETRICS.md).
  - **Current**: met in mbse-schemas 0.28.0 (checked in its main at cf9dc15: PAR-05 to PAR-08 pass in both
    languages, at 100% coverage).
- <a id="CAP-320"></a>**CAP-320: schema and value references** · proposed · mbse-schemas' `References` defines
  `References.OfSchema`, a schema object's reference, whose path starts at the singleton `"."`, refining
  `References.OfObject` or following its pattern; and `References.OfValue`, data that holds a value of any schema. A
  schema argument, as in `References.OfSchema[Schemas.OfObject]`, constrains the kind of schema referenced, and
  validation checks it. *Implements* [FEA-033: model parameters](../features/FEA-033.md). *Relates to* [CAP-311: references stabilized](#CAP-311),
  [the Context + References + Changes cleanup proposal](../../proposals/CONTEXT-REFERENCES-CHANGES.md).
  - **Current**: met in mbse-schemas 0.33.0 (checked in its main at ea28954: REF-18 to REF-20 pass in both languages, at
    100% coverage).
- <a id="CAP-319"></a>**CAP-319: contexts as schema data** · proposed · mbse-schemas' `Contexts` defines a context as
  value schemas, `Contexts.OfVariable`, `Contexts.OfSymbol` and `Contexts.OfParameter`, each a name and what it is
  assigned or bound to, by reference. A context is the standardized argument of a procedure, coupled or decoupled,
  and validation takes one in place of a plain mapping; a sub-context is a copied context. *Implements*
  [FEA-033: model parameters](../features/FEA-033.md) and [PRI-018: no model needs code to read or write](../PRINCIPLES.md#PRI-018). *Relates to* [CAP-313: parameter references valid where their parameters are assigned or bound](#CAP-313),
  [CAP-320: schema and value references](#CAP-320), [the Context + References + Changes cleanup proposal](../../proposals/CONTEXT-REFERENCES-CHANGES.md).
  - **Current**: met in mbse-schemas 0.33.0 (checked in its main at ea28954: CTX-01 to CTX-04 and PAR-09 to PAR-12 pass in both languages, at
    100% coverage).
- <a id="CAP-335"></a>**CAP-335: a sub-context that keeps only named entries** · proposed · A context gives a sub-context
  that keeps only the entries it is given the names of, a copied context as every sub-context is, so that a procedure
  keeping a context by a language's scoping rules can drop the names a scope no longer binds, as validating a mutation
  expression drops a reduce's symbols and keeps only what every branch of a partition binds, in mbse-schemas, in Python
  and TypeScript. As the user decided, choosing it over a validation that never narrows its context. *Implements*
  [FEA-033: model parameters](../features/FEA-033.md). *Relates to* [CAP-319: contexts as schema data](#CAP-319), [CAP-313: parameter references valid where their parameters are assigned or bound](#CAP-313),
  [CAP-326: ownership checked in upsert clauses](CAP-326.md).
  - **Current**: met in mbse-schemas 0.47.0 as `Contexts.keeping` (checked at 249336e, merged into its main as a61ac76: CTX-05
    and both suites pass in both languages at 100% coverage).
- <a id="CAP-321"></a>**[CAP-321: changes gathered as schema data](CAP-321.md)** · adopted · mbse-schemas' `Changes` gathers what a
  transaction changed as a `Changes.Transaction` value, through its builders, with no bespoke structure between: no
  `_Gathered`, and no effect expression written and translated mapping by mapping into a `Changes.Transaction`'s
  plain form. Applying a journal, and a cache layer's rewriting of a layer below's changes, read a
  `Changes.Transaction` through the visitors. Its schemas are value objects that name what they change by `References`;
  an entry change is inserted or removed, and each kind of change a union of its actions. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md) and
  [PRI-018: no model needs code to read or write](../PRINCIPLES.md#PRI-018). *Relates to* [CAP-270: a transaction's changes observed at its commit](#CAP-270),
  [the Context + References + Changes cleanup proposal](../../proposals/CONTEXT-REFERENCES-CHANGES.md).
  - **Current**: met in mbse-schemas 0.33.0 (checked in its main at ea28954: CHG-15, CHG-16 and BLW-14 pass in both languages, at
    100% coverage).
### Deterministic object identity

- <a id="CAP-338"></a>**CAP-338: a change clears a relation's entries** · proposed · mbse-schemas' `Changes` gains a
  change that clears every entry of an object's adjacency in one action, beside `Changes.OfEntry.Insert` and
  `Changes.OfEntry.Remove`, so that a journal speaks the relations' whole vocabulary of changes, in Python and
  TypeScript. As the user put it: "The vocabulary of changes for relations is simply `insert` `clear` `remove`."
  *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md). *Relates to*
  [CAP-321: changes gathered as schema data](#CAP-321), [CAP-272: surgical mutations of a property's value](#CAP-272).
  - **Current**: not met.
- <a id="CAP-328"></a>**[CAP-328: changes recorded by the visitors as clauses write them](CAP-328.md)** · proposed · The
  mutation expression interpreter gives each clause visitors that record what the clause writes and reads, each write
  recorded as a change in the journal language when it is made and passed to the cache that the interpreter
  instantiated, so that a transaction's journal, coalesced to its net effect at commit, and a frame's journal are what
  the visitors recorded, not a comparison of state, in mbse-schemas, in Python and TypeScript. It fixes what
  [CAP-321: changes gathered as schema data](CAP-321.md) states and the code does not yet do. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md) and
  [PRI-018: no model needs code to read or write](../PRINCIPLES.md#PRI-018).
  - **Current**: not met. `Changes.gather` and `Changes.state` rebuild each journal from state before and after,
    reading values back through the interpreter's hooks (mbse-schemas main at 808b08e).
- <a id="CAP-118"></a>**[CAP-118: singletons, owned and counted objects](CAP-118.md)** · adopted · A reference object
  is a singleton, owned or counted, as its schema declares, and nothing about its identity is drawn at random.
  *Implements* [FEA-026: deterministic object identity](../features/FEA-026.md).
  - **Current**: met in mbse-schemas 0.20.0.
- <a id="CAP-119"></a>**[CAP-119: owned objects found by their owner's reference and key](CAP-119.md)** · adopted · An
  owned object is found by its owner's reference and its key, each owner's adjacency called with the keys of the entry
  that leads to it, and its reference is read off its ownership entries. *Implements*
  [FEA-026: deterministic object identity](../features/FEA-026.md).
  - **Current**: met in mbse-schemas 0.20.0.
- <a id="CAP-120"></a>**[CAP-120: owned objects named and placed when built](CAP-120.md)** · adopted · An owned
  object's keys are generated from its owning relation's key patterns, and an object built without an owner is given the
  one owner possible when its transaction ends. *Implements* [FEA-026: deterministic object identity](../features/FEA-026.md).
  - **Current**: met in mbse-schemas 0.20.0.
- <a id="CAP-121"></a>**[CAP-121: owned objects deleted in cascade](CAP-121.md)** · adopted · Removing an owned
  object's owning entry deletes it, and in cascade everything it owns, within the transaction. *Implements*
  [FEA-026: deterministic object identity](../features/FEA-026.md).
  - **Current**: met in mbse-schemas 0.20.0.
- <a id="CAP-234"></a>**[CAP-234: an object no entry owns deleted](CAP-234.md)** · adopted · An object that no entry
  owns is deleted, by counting the relation entries that link it. *Implements*
  [FEA-026: deterministic object identity](../features/FEA-026.md). *Relates to* [CAP-121: owned objects deleted in cascade](CAP-121.md).
  - **Current**: not met; not yet in priority scope.
- <a id="CAP-123"></a>**[CAP-123: schema objects identified by object reference](CAP-123.md)** · adopted · A named
  schema object's identity is its object reference from the root module; an unnamed one has none, and is written nested
  in the one object that links it. *Implements* [FEA-026: deterministic object identity](../features/FEA-026.md).
  - **Current**: met in mbse-schemas 0.21.0.
- <a id="CAP-130"></a>**[CAP-130: references to objects, entries and frames](CAP-130.md)** · proposed · An object, a
  relation entry and a frame each have a reference, a value written and read as any, which resolves to what it
  designates in a store. *Implements* [FEA-026: deterministic object identity](../features/FEA-026.md).
  - **Current**: met in mbse-schemas 0.25.0.
- <a id="CAP-132"></a>**[CAP-132: paths retired for references](CAP-132.md)** · adopted · Paths are retired: references
  designate objects, entries and frames, and a path is internal to an object reference; no API takes or returns a bare
  one. *Implements*
  [FEA-026: deterministic object identity](../features/FEA-026.md).
  - **Current**: not met.
- <a id="CAP-133"></a>**[CAP-133: no durable references to counted objects](CAP-133.md)** · adopted · Nothing holds a
  durable reference to a counted object: the executor finds what an upsert made without one. *Implements*
  [FEA-026: deterministic object identity](../features/FEA-026.md).
  - **Current**: not met.
- <a id="CAP-253"></a>**[CAP-253: counted objects (serialization)](CAP-253.md)** · superseded by
  [INI-082: eliminate counted objects](../../proposals/PRIORITIES.md#ini-082--eliminate-counted-objects) · Counted objects, which have no reference, were to be serialized where they are left out, the no-code
  views' records and streams and the object and relation browsers. Counted objects are deprecated instead.

### Transactions

- <a id="CAP-293"></a>**CAP-293: an entry inserted against a unique clause refuses its transaction** · proposed · A
  transaction that removed nothing by a removal from a relation, and inserts an entry of it which, with the entries
  held, breaks a unique clause the relation declares, is refused at its commit, alike in every store that applies it;
  an entry inserted again that is held already breaks nothing. It refuses the append that collides: a writer appending
  `b` to a container whose last was `a` removes `Last(container, a)` and inserts `Last(container, b)` in one
  transaction, and where another has appended first, "if - Last(container,a) is ignored because it has no effect then
  applying +Last(container,b) violates the unique clause", as the user put it (2026-11-12). Checking is otherwise on
  request ([PRI-007: three-valued checking on request](../PRINCIPLES.md#PRI-007)): data that breaks a clause with no removal that removed nothing is
  written, and reported when checked. In mbse-schemas, in Python and TypeScript, with no dependency on constraints,
  which are still being built. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-schemas 0.26.14 (checked in its main at 1bbd199: TXN-16 and TXN-17 pass in both
    languages, at 100% coverage).
- <a id="CAP-124"></a>**[CAP-124: writes all-or-nothing in transactions](CAP-124.md)** · adopted · Every write to a
  store is part of a transaction, under an id the program gives, which commits all of its writes or none, each store's
  apart from another's. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-schemas 0.22.0.
- <a id="CAP-315"></a>**[CAP-315: every read within a transaction or through a follow](CAP-315.md)** · adopted · Every
  read of a store's data happens within a transaction that the store's layer interprets, as every write does, or through a
  follow, whose follower reads what the follow delivers; a read with no transaction open is refused, and a reference
  is resolved by a transaction whose symbol is given it. A visitor of a store's data lives only within the
  transaction that made it, and a frame holds references and values. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md). *Relates to*
  [CAP-124: writes all-or-nothing in transactions](CAP-124.md), [CAP-308: stacking by mutation transactions, in one round trip](#CAP-308).
  - **Current**: not met. Its first stage is met in mbse-schemas 0.26.28: no function resolves a reference from
    outside a transaction, and a map whose symbol is given a reference resolves it. Its second stage is met in
    mbse-schemas 0.27.0 (checked in its main at c64cb18, PR #47: every suite passes in both languages, at 100%
    coverage): a visitor is refused after its transaction, and a frame holds references and assignments. The
    repositories that depend on it are not yet migrated: mbse-journals, mbse-rest, mbse-dynamodb, mbse-diagrams,
    mbse-expressions and mbse-demo-apps.
- <a id="CAP-329"></a>**CAP-329: mbse-expressions reads within a transaction or through a follow** · superseded by [CAP-353: every operation on expressions reads state through symbols and a context](#CAP-353) ·
  mbse-expressions reads a store's data only within a transaction or through a follow, as
  [CAP-315: every read within a transaction or through a follow](CAP-315.md) has every reader do, so that it runs on mbse-schemas' current release, in Python and TypeScript.
  *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-expressions 0.17.0, which reads only within transactions and runs on mbse-schemas 0.47.0 as it is
    (merged into its main as 1d7851a: both suites pass in both languages at 100% coverage).
- <a id="CAP-125"></a>**[CAP-125: imperative transaction scope](CAP-125.md)** · adopted · Code that calls builders
  writes within a transaction's imperative scope, all or nothing, as an expression's terms do. *Implements*
  [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-schemas 0.22.0.
- <a id="CAP-127"></a>**[CAP-127: snapshots made of transactions](CAP-127.md)** · adopted · A store's snapshot is two
  transactions, its schemas then its data, and reading one replays them. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-schemas 0.22.0.
- <a id="CAP-128"></a>**[CAP-128: graphs sent as one-transaction documents](CAP-128.md)** · adopted · A graph sent
  without its store is one transaction, its counted objects numbered within it, and the owned objects and singletons it
  links referred to by object reference. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-schemas 0.22.0.
- <a id="CAP-129"></a>**[CAP-129: journals replayed by execution](CAP-129.md)** · adopted · A journal is the list of
  transactions as submitted, replayed by executing each again. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-schemas 0.22.0.
- <a id="CAP-270"></a>**CAP-270: a transaction's changes observed at its commit** · proposed · What a transaction
  changed, the objects it created and deleted, the relation entries it inserted and removed and the properties it set
  and cleared, is given to whoever observes the store at its commit, as its effect (CAP-269). A counted object is
  immutable: a change to one is copied on write, a new object, in Python and TypeScript. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-schemas 0.26.11 (checked in its main at 7224b17: suite CHG passes in both languages, at
    100% coverage).
- <a id="CAP-271"></a>**CAP-271: the journal language** · proposed · A journal transaction is a transaction's symbols,
  each bound to an object by its reference or to a new object of a schema, then its mutations, in order: relation
  entries added and removed, and properties mutated by mbse-schemas' verbs, each value written by its property's schema.
  Applying a journal transaction is idempotent, and its symbols are its own. It is a transaction expression of
  mbse-schemas' own schemas, with no schema of its own, in mbse-schemas, in Python and TypeScript, as
  [the journals proposal](../../proposals/JOURNALS.md) states: the form a store reports its changes in, for now, which a
  journal records as data of its own, since mutation-transaction streams and change journals "are not the same
  language - yet", as the user decided. *Implements*
  [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-schemas 0.26.11 (checked in its main at 7224b17: suite CHG passes in both languages, at
    100% coverage).
- <a id="CAP-269"></a>**CAP-269: transactions resolved into their effects** · proposed · A transaction's changes
  (CAP-270) are written as a journal transaction (CAP-271), its effect, which a reader sections exactly, without
  evaluating the expression again or reading the store it ran against; a counted object is written by value where it is
  linked, in mbse-schemas, in Python and TypeScript. *Implements*
  [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-schemas 0.26.11 (checked in its main at 7224b17: suite CHG passes in both languages, at
    100% coverage).
- <a id="CAP-272"></a>**CAP-272: surgical mutations of a property's value** · proposed · A journal transaction mutates a
  part of a property's value by the verbs of its schema kind, a container's items inserted before or after an item,
  first or last, removed or cleared, a union's branch or an intersection's part, and clears any value, in mbse-journals,
  in Python and TypeScript. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: not met.
- <a id="CAP-134"></a>**[CAP-134: transactions recorded with provenance](CAP-134.md)** · proposed · Each transaction
  that writes is recorded with when and where it ran, its session and its identity, and linked to the objects it created
  or last modified, for the schemas an app chooses. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: met in mbse-schemas 0.26.3.
- <a id="CAP-135"></a>**[CAP-135: provenance records reproducible and attributable](CAP-135.md)** · proposed · Every
  transaction's provenance record is reproducible and attributable: none gets a random `uid`, the clock's time or the
  shared session `unknown`, whether it comes from an imperative scope or from an expression that names none.
  *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: not met.

- <a id="CAP-164"></a>**[CAP-164: subsequent snapshots sent as transactions](CAP-164.md)** · proposed · A stateful writer sends a store's later snapshots as the transactions since the last, without its modules and schemas again. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md).
  - **Current**: not met.
- <a id="CAP-178"></a>**[CAP-178: an object's provenance read through its own named adjacencies](CAP-178.md)** · adopted · An
  object whose schema has a history links its provenance records through named adjacencies of its own, so that they
  are read from its side, not by a map over every record. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md). *Relates to*
  [CAP-134: transactions recorded with provenance](CAP-134.md).
  - **Current**: not met (checked in mbse-schemas 0.26.4: `Provenance.extend` gives anonymous adjacencies).
- <a id="CAP-206"></a>**[CAP-206: transactions sent and answered as mutations over REST](CAP-206.md)** · proposed · mbse-rest sends and answers transactions as mutations, the primary if not exclusive encoding and serialization of its queries and responses. *Implements* [FEA-030: clean mutation-based transactional API](../features/FEA-030.md). *Relates to* [CAP-012: logical view endpoints](CAP-012.md).
  - **Current**: not met.

### Mutations as queries

- <a id="CAP-131"></a>**[CAP-131: frames witness values and entries](CAP-131.md)** · adopted · A frame witnesses the
  property values and relation entries it asserts, each by its objects' references. *Implements*
  [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: met in mbse-schemas 0.26.3.
- <a id="CAP-137"></a>**[CAP-137: patterns of symbols, variables and specs](CAP-137.md)** · proposed · A pattern
  declares symbols bound to reference objects and variables assigned values, and its spec says what must hold of a
  frame, all as schema data. *Implements* [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: met in mbse-schemas 0.22.0.
- <a id="CAP-331"></a>**CAP-331: a pattern's spec held as schema data** · proposed · A pattern's spec is a member that
  `Schemas.OfPattern` declares, a container of the `Mutations` clauses it holds, written through the `Mutations`
  builders and read through their visitors, each value it gives read by the schema of the property it is given to, so
  that a pattern's spec is schema data as [CAP-137: patterns of symbols, variables and specs](CAP-137.md) states, in mbse-schemas, in Python and TypeScript.
  *Implements* [FEA-027: mutations as queries](../features/FEA-027.md) and [PRI-003: everything is schema data](../PRINCIPLES.md#PRI-003).
  - **Current**: met in mbse-schemas 0.43.0 (checked at dca1212, merged into its main as 6868407: both suites pass in
    both languages at 100% coverage, the conformance corpora regenerated and byte-identical between them).
- <a id="CAP-138"></a>**[CAP-138: mutation expressions over frame streams](CAP-138.md)** · adopted · A transaction's
  expression is a chain of terms, map, reduce, partition, update and upsert, each consuming and producing a stream of
  frames. *Implements* [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: met in mbse-schemas 0.22.0.
- <a id="CAP-139"></a>**[CAP-139: upserts find before they create](CAP-139.md)** · adopted · An upsert finds the object
  its spec designates before it creates one: an owned object by its owning entry, a counted one by what made it, a
  schema object by its name. *Implements* [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: met in mbse-schemas 0.22.0.
- <a id="CAP-140"></a>**[CAP-140: entries removed through a spec](CAP-140.md)** · proposed · A spec removes entries as
  it inserts them, through an adjacency's `remove` and `clear`. *Implements* [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: met in mbse-schemas 0.23.0.
- <a id="CAP-141"></a>**[CAP-141: queries start from a referenced object](CAP-141.md)** · proposed · A pattern's symbol
  may be given a reference in place of a schema, binding the one object it designates, so that a query starts from it.
  *Implements* [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: met in mbse-schemas 0.26.3.
- <a id="CAP-142"></a>**[CAP-142: expressions evaluated in queries](CAP-142.md)** · adopted · The executor evaluates
  the expressions of a query: a pattern's `requires` and variables, a collector's fold, a branch's condition.
  *Implements* [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: blocked: its evaluation is mbse-expressions', in its port ([CAP-142: expressions evaluated in queries](CAP-142.md#blocked)).
- <a id="CAP-144"></a>**[CAP-144: transactions sharded and run in parallel](CAP-144.md)** · adopted · A transaction is
  divided into shards that run in parallel, as MapReduce runs, with the same effect as run in order. *Implements*
  [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: not met.
- <a id="CAP-145"></a>**[CAP-145: queries over a distributed persistent store](CAP-145.md)** · proposed · Queries run
  over a persistent store distributed beyond one process, through a transactional cache, with certificates that track
  their writes. *Implements* [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: not met.
- <a id="CAP-146"></a>**[CAP-146: queries planned from specs and constraints](CAP-146.md)** · proposed · The executor
  plans a query from its patterns' specs and constraints, rather than enumerating each cross product. *Implements*
  [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: not met.
- <a id="CAP-174"></a>**[CAP-174: a spec that clears then inserts holds when re-run](CAP-174.md)** · **[NEVER]** · A clear is an
  operation whose effect depends on what the adjacency holds when it runs, which the expression neither states nor a
  journal records, so no rule makes a spec that clears then inserts write nothing when run again; the changes are
  recorded in the order in which they happen, as the user marks it: "the changes record in the order they happen".
  *Implements* [FEA-027: mutations as queries](../features/FEA-027.md). *Relates to* [CAP-140: entries removed through a spec](CAP-140.md).
  - **Current**: [NEVER]. mbse-schemas records a clear and the inserts after it as the changes they make.
- <a id="CAP-318"></a>**[CAP-318: support for decoupled code](CAP-318.md)** · proposed · Code outside a store's
  mutation expressions works with the frames the store gives back, which survive their transaction with no guarantee
  that their data is fresh; a frame is its journal, and holds only the state that its path references.
  *Implements* [FEA-027: mutations as queries](../features/FEA-027.md). *Relates to*
  [CAP-138: mutation expressions over frame streams](CAP-138.md),
  [CAP-315: every read within a transaction or through a follow](CAP-315.md).
  - **Current**: not met.
- <a id="CAP-334"></a>**CAP-334: a frame's journal built only when it is read** · proposed · A frame that a transaction
  gives back builds its journal only when code reads it, so that a caller that reads only the stream's outcome, or a
  frame's bindings, pays nothing for the journals it does not read, the journal being the same when read as it is
  built today, in mbse-schemas, in Python and TypeScript. It fixes what building every frame's journal costs
  [CAP-318: support for decoupled code](#CAP-318)'s callers. *Implements* [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: not met. Each frame's journal is built as the frame is given back (`Transactions._given_back`), read
    or not: mbse-diagrams' placement of the PLC example took about 400 s, against 51 s before frames carried journals.
- <a id="CAP-324"></a>**[CAP-324: include and exclude terms](CAP-324.md)** · proposed · Two mutation term kinds,
  `Mutations.OfInclude` and `Mutations.OfExclude`, bridge to decoupled code: an include term fetches the properties and the
  adjacencies' entries it lists into each frame, for every object a symbol binds, without recursing into the objects
  an entry links, and an exclude term filters them out, in mbse-schemas, in Python and TypeScript.
  *Implements* [FEA-027: mutations as queries](../features/FEA-027.md). *Relates to* [CAP-318: support for decoupled code](#CAP-318),
  [CAP-323: logical views on the client, over the Store](#CAP-323).
  - **Current**: met in mbse-schemas 0.42.0 (checked at 41a3346, merged into its main as c835264: INC-01 to INC-05 pass
    in both languages, at 100% coverage).
- <a id="CAP-326"></a>**[CAP-326: ownership checked in upsert clauses](CAP-326.md)** · proposed · Mutation expression
  validation, run on request and statically on the expression, reports an upsert clause in which a symbol given an owned schema comes without its owning entry, or with
  more than one, so that every object an upsert creates is placed by its owner and its keys, written out in the clause,
  in mbse-schemas, in Python and TypeScript. *Implements* [FEA-027: mutations as queries](../features/FEA-027.md). *Relates to* [CAP-139: upserts find before they create](CAP-139.md),
  [CAP-141: queries start from a referenced object](CAP-141.md).
  - **Current**: met in mbse-schemas 0.47.0, checked on request by `Transactions.validate` (checked at 249336e, merged into its
    main as a61ac76: TXN-25 and both suites pass in both languages at 100% coverage).

### One Store interface, lazy by default

- <a id="CAP-283"></a>**CAP-283: a store given a store below** · proposed · `Builders.Store` is given the store below
  it, or none, and reads its committed data through it; given none, it holds what is written to it, in memory, as it
  does today, the test double for a front end or a back end alone, in mbse-schemas, in Python and TypeScript, as
  [the stacked stores proposal](../../proposals/STACKED-STORES.md) states. *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md).
  - **Current**: met in mbse-schemas 0.26.15 (checked in its main at 0f0fb57: BLW-01..08 pass in both languages, at
    100% coverage).
- <a id="CAP-284"></a>**CAP-284: objects loaded on demand** · superseded by [CAP-310: a cache layer's partial-aware interpretation](#CAP-310) · A store given a store below loads an object's
  values and entries when they are first read, and keeps them; an object an entry links that is not yet loaded is held
  as `Proxies._Unresolved`, a placeholder that holds the object's reference until the link is read, when the store loads
  the object, in mbse-schemas, in Python and TypeScript.
  [CAP-308: stacking by mutation transactions, in one round trip](#CAP-308) retires the placeholder for a
  `References.OfObject`. *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md).
  - **Current**: met in mbse-schemas 0.26.15 (checked in its main at 0f0fb57: BLW-01..08 pass in both languages, at
    100% coverage).
- <a id="CAP-285"></a>**CAP-285: writes through, others' writes in** · proposed · A store given a store below sends each
  transaction it commits to it as its effect ([CAP-270: a transaction's changes observed at its commit](README.md#CAP-270)), and applies each effect the store below
  observes to what it has loaded, in mbse-schemas, in Python and TypeScript. *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md).
  - **Current**: met in mbse-schemas 0.26.16 (checked in its main at 21da28d: BLW-01..13 pass in both languages, at
    100% coverage).
- <a id="CAP-286"></a>**CAP-286: an extent through ownership** · proposed · A store's extent of a schema is found from
  the ownership paths its schemas give from the singletons, by closing the ownership relations along them, loading
  nothing ahead; closing ownership is a store method, which a store below may answer in one call, in mbse-schemas, in
  Python and TypeScript. *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md).
  - **Current**: not met.
- <a id="CAP-287"></a>**CAP-287: lazy or eager, tuned when it runs** · proposed · What a store loads ahead, and what it
  keeps or lets go, are settings given when it runs, lazy by default, never code that uses it, in mbse-schemas, in
  Python and TypeScript. *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md).
  - **Current**: not met.
- <a id="CAP-304"></a>**CAP-304: a store below that answers later** · superseded by [CAP-308: stacking by mutation transactions, in one round trip](README.md#CAP-308) · A store below may give one object
  (`document`), and commit or refuse a transaction's changes, later, as a promise, so that a store over a network, such as
  mbse-rest's client in a browser, blocks nothing while it waits; building a transaction's expression loads nothing,
  a symbol's schema being the object's where it is present, else the one its object reference implies; in mbse-schemas, in
  TypeScript, and in Python where the interface is shared. *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md).
  - **Current**: not met.
- <a id="CAP-306"></a>**CAP-306: a public store-below interface** · superseded by
  [CAP-308: stacking by mutation transactions, in one round trip](README.md#CAP-308) · What a store asks of the store
  below it is a public interface of mbse-schemas, which a store below implements without being a `Builders.Store` nor
  overriding any of its private methods: one object, written as one transaction (`document`), by its object reference, a
  transaction's changes given as plain data and committed or refused, what it committed of them given back, an install,
  a transaction that writes schemas, run, each committed transaction reported to its followers in order, and whether it
  records transactions (`Provenance`); mbse-dynamodb's store and mbse-rest's client and service are written against it
  alone, in mbse-schemas, in Python and TypeScript. *Implements*
  [FEA-028: one Store interface, lazy by default](../features/FEA-028.md). *Relates to*
  [PRI-043: framework interfaces authoritative and versatile](../PRINCIPLES.md#PRI-043).
  - **Current**: built in mbse-schemas 0.26.24 (`Stores.Below`), mbse-rest and mbse-dynamodb written against it; to be
    removed as CAP-308 replaces it.
- <a id="CAP-308"></a>**CAP-308: stacking by mutation transactions, in one round trip** · proposed · A stack of stores
  has one interface, the Store interface's own: a client sends a mutation transaction, whose embedded queries mix reads,
  computations and writes of references, properties and adjacencies, and receives a stream of frames; each layer passes
  the transaction to the layer below and streams frames back, so that it goes down the stack and comes back up in one round
  trip, always processed as a stream, the lowest layer executing it within its database's transaction; a client receives
  a frame with the same symbol bindings more than once, each later arrival replacing the one before; the vocabulary of
  mutations adjusted where the layers need it; each layer interpreting it with an interpreter of its own, coupled
  with the layer, which drives the transaction over what the layer holds
  ([the stacked stores proposal](../../proposals/STACKED-STORES.md#a-cache-layer-and-the-layer-below)); in
  mbse-schemas, in Python and TypeScript, with mbse-rest and mbse-dynamodb as layers. *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md),
  [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: in part, in mbse-schemas 0.32.0 (checked in its main at c6b38d1: a transaction's suffix executed over
    a stream of frames on the transaction, suites EXE and BLW pass in both languages, at 100% coverage); mbse-rest and
    mbse-dynamodb as layers are stage 3.
- <a id="CAP-309"></a>**[CAP-309: errors annotated on frames](CAP-309.md)** · adopted · An error that occurs while a mutation
  transaction is processed is annotated on the frames it concerns; an unresolvable error partway through interpreting
  the expression gives a partially bound frame, preferred to none; in mbse-schemas, in Python and TypeScript. A
  transaction a frame's error refuses, or an error found in checking its expression before any frame is made, is
  refused as its stream's outcome, the last item `store.transduce` gives, not raised ([the stacked stores proposal](../../proposals/STACKED-STORES.md#a-cache-layer-and-the-layer-below)).
  *Implements* [FEA-027: mutations as queries](../features/FEA-027.md).
  - **Current**: met in mbse-schemas 0.26.26 (checked in its main at 40c408c: TXN-18 to TXN-20 and REF-10 pass in both
    languages, at 100% coverage); a layer of a stack streaming the annotated frames is CAP-308's.
- <a id="CAP-310"></a>**[CAP-310: a cache layer's partial-aware interpretation](CAP-310.md)** · proposed · A cache
  layer, a store over another, interprets each input frame of a mutation transaction over its cache, reading only;
  where it holds nothing to bind a symbol, it forwards the partial frame to the layer below, and writes go through to
  the layer that persists them; each frame that comes back, carrying the changes made below as `Changes` data, it
  applies to its cache and gives to the client, an error forwarded as it is, a partial frame interpreted again there,
  and the stream ends with a completion marker
  ([the stacked stores proposal](../../proposals/STACKED-STORES.md#a-cache-layer-and-the-layer-below)); in
  mbse-schemas, in Python and TypeScript. *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md).
  - **Current**: met within one process in mbse-schemas 0.32.0 (checked in its main at c6b38d1: suite BLW-01..13
    passes in both languages, at 100% coverage); across processes, stage 3.
- <a id="CAP-325"></a>**[CAP-325: a cache layer's knowledge of each member](CAP-325.md)** · proposed · A cache layer
  keeps, for each property and each adjacency of each object it holds, whether it knows that member, apart from the
  value or the entries it holds, answers a read from its cache only where the read touches members it knows, and
  learns each member passively from the journals, the follow and the writes that pass through it, in mbse-schemas, in
  Python and TypeScript. *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md). *Relates to* [CAP-310: a cache layer's partial-aware interpretation](#CAP-310),
  [CAP-324: include and exclude terms](#CAP-324).
  - **Current**: not met.
- <a id="CAP-322"></a>**CAP-322: transducers composed on one store** · proposed · Transducers that `store.transduce`
  gives compose on the store that made them, `second(first(inputs))`, each its own transaction, which needs a store to
  hold several transactions open at once (the transaction-object proposal); and, where a caller asks, two composed run
  as one transaction, all or nothing ([the stacked stores proposal](../../proposals/STACKED-STORES.md#a-cache-layer-and-the-layer-below)).
  As the user decided (2026-11-29): "give transducer composition a CAP-XXX of its own for future support". In
  mbse-schemas, in Python and TypeScript. *Implements* [FEA-027: mutations as queries](../features/FEA-027.md). *Relates to*
  [CAP-308: stacking by mutation transactions, in one round trip](#CAP-308).
  - **Current**: not met. mbse-schemas 0.41.0 composes transducers across two stores alone: a store refuses a second
    transaction open ("transactions do not nest").
- <a id="CAP-149"></a>**[CAP-149: data accessed through the store protocol](CAP-149.md)** · adopted · An object's
  property values, a value object's, and the entries linking an object are read and written through `Visitors.OfStore`,
  which a transaction's `Proposals` implements. *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md).
  - **Current**: met in mbse-schemas 0.22.0.

- <a id="CAP-161"></a>**[CAP-161: isolated stores, their data reached only through them](CAP-161.md)** · proposed · Code reaches a store's objects only through the store; stores are isolated, and a store's data is what its singletons reach. Code finds schemas, which no store holds, through a Directory ([CAP-350: singletons looked up through a Directory](CAP-350.md)). *Implements* [FEA-028: one Store interface, lazy by default](../features/FEA-028.md).
  - **Current**: met in mbse-schemas 0.26.4 (checked in the code at 0.26.4: "the object belongs to another store").
### Excluding imperative visitor expressions

- <a id="CAP-136"></a>**[CAP-136: one finisher for every build](CAP-136.md)** · proposed · A single `done()` replaces
  `create`, `update` and `clone`. *Implements* [FEA-029: excluding imperative visitor expressions](../features/FEA-029.md).
  - **Current**: not met.
- <a id="CAP-148"></a>**[CAP-148: sense inferred by the executor](CAP-148.md)** · proposed · Whether a build creates,
  updates or clones is inferred from the object's identity information and its schema's value or reference distinction,
  with callbacks from caller to callee. *Implements* [FEA-029: excluding imperative visitor expressions](../features/FEA-029.md).
  - **Current**: not met.
- <a id="CAP-143"></a>**[CAP-143: specs declarative, no read-modify-write](CAP-143.md)** · proposed · A spec cannot read
  in order to write: a builder in a spec context is a writer, so that a spec is declarative. *Implements*
  [FEA-029: excluding imperative visitor expressions](../features/FEA-029.md).
  - **Current**: not met.

### Schemas and singletons declared in code by global constructors

- <a id="CAP-348"></a>**[CAP-348: schemas and other singletons built by fluent callbacks in global constructors](CAP-348.md)** · proposed · A module
  declares each schema, and each other singleton, as a global that `Create` gives when the module is first loaded,
  with no store and no transaction open, and the fluent builder callbacks that define it run on first use. *Implements* [FEA-060: schemas and singletons declared in code by global constructors](../features/FEA-060.md).
  - **Current**: met in mbse-schemas 0.49.0 (checked on its branch `per-schema-specs` at 153f776: suite GLB passes in
    both languages at 100% coverage).
- <a id="CAP-349"></a>**[CAP-349: a schema or another singleton named on the wire by its creator](CAP-349.md)** · proposed · The wire
  names a schema, or another singleton, by the string its creator gives it where it is declared, and a declaration that
  names an existing singleton reuses it. *Implements* [FEA-060: schemas and singletons declared in code by global constructors](../features/FEA-060.md).
  - **Current**: not met.
- <a id="CAP-350"></a>**[CAP-350: singletons looked up through a Directory](CAP-350.md)** · proposed · Client code
  looks a singleton up by its name through `interface Directory`, which gives a read-only builder of it, and
  `interface Store` no longer looks singletons up. *Implements* [FEA-060: schemas and singletons declared in code by global constructors](../features/FEA-060.md).
  - **Current**: not met.
- <a id="CAP-351"></a>**[CAP-351: schemas and singletons serialized and deserialized by reference](CAP-351.md)** · proposed · A
  serializer writes every schema and singleton by its name, and a deserializer, given a Directory, reads the name back
  as the singleton the Directory holds, or as missing, the object then read as unformatted plain data. *Implements*
  [FEA-060: schemas and singletons declared in code by global constructors](../features/FEA-060.md).
  - **Current**: not met.

### Decoupled client code

- <a id="CAP-352"></a>**[CAP-352: new data built by fluent callbacks, in a transaction or not](CAP-352.md)** · proposed · Client
  code builds new data with the same fluent callbacks whether or not a transaction is open, and does not need to know
  which. *Implements* [FEA-061: decoupled client code](../features/FEA-061.md).
  - **Current**: not met.

### The framework built on its own protocols

- <a id="CAP-126"></a>**[CAP-126: schema objects read through the store protocol](CAP-126.md)** · adopted · Schema
  objects are read and written through `Visitors.OfStore`, as data is, not field by field, keeping the rule that a
  change to an existing schema is seen once its transaction commits. *Implements*
  [FEA-037: the framework built on its own protocols](../features/FEA-037.md).
  - **Current**: not met (checked in mbse-schemas 0.26.4: field reads, and `_defers` and `_pending` in `Builders`).
- <a id="CAP-173"></a>**[CAP-173: spec items written through ordinary builders over a mutation sink](CAP-173.md)** · proposed · A
  spec item is written through the builders data objects get, over a sink that records mutations rather than writing a
  store, not through a tracer of its own. *Implements* [FEA-037: the framework built on its own protocols](../features/FEA-037.md). *Relates to*
  [CAP-136: one finisher for every build](CAP-136.md).
  - **Current**: not met (checked in mbse-schemas 0.26.4: `Transactions._Recorder`, TypeScript's `Recorder`).

### Documentation organized by semantic role

- <a id="CAP-244"></a>**CAP-244: mbse-programs' cross-repository links in the agreed forms** · proposed · mbse-programs' links into other repositories are GitHub URLs in markdown and `mbse:` links in skills and source comments, as `update_link_forms.py --check` verifies, and its links are labeled by title, as `update_doc_titles.py --check` verifies. *Implements* [FEA-057: documentation organized by semantic role](../features/FEA-057.md).
  - **Current**: not met; waits on mbse-programs' overhaul.
- <a id="CAP-245"></a>**CAP-245: mbse-programs' skill linking its notebook cases** · proposed · mbse-programs' skill gives why, when and how in general terms, and links each practice's notebook case in Python and TypeScript; every how it teaches has a case, as its SKL-04 checks. *Implements* [FEA-057: documentation organized by semantic role](../features/FEA-057.md).
  - **Current**: not met; waits on mbse-programs' overhaul.
- <a id="CAP-246"></a>**CAP-246: mbse-codegen-python's tutorials** · proposed · Tutorials, in Python and TypeScript, show Python source generated from schemas and schemas round-tripped through Python ([CAP-027: Python3 source generated from schemas](CAP-027.md), [CAP-039: schemas round-trip through Python3](CAP-039.md)), each step a case run in both languages. *Implements* [FEA-057: documentation organized by semantic role](../features/FEA-057.md).
  - **Current**: not met; waits on mbse-codegen-python's port.
- <a id="CAP-247"></a>**CAP-247: mbse-codegen-python's skill linking its notebook cases** · proposed · mbse-codegen-python's skill links each practice's notebook case in Python and TypeScript, as the other repositories' skills do, checked by its SKL-04. *Implements* [FEA-057: documentation organized by semantic role](../features/FEA-057.md).
  - **Current**: not met; waits on CAP-246.
- <a id="CAP-248"></a>**CAP-248: skill gaps found automatically** · proposed · A check, beside SKL-03, flags a skill practice that teaches a how but links no notebook case, so that a gap, which is a bug, is caught by a test rather than by review. *Implements* [FEA-057: documentation organized by semantic role](../features/FEA-057.md).
  - **Current**: met (SKL-04, in both languages: mbse-schemas#22, mbse-expressions#22, mbse-patterns#8).
- <a id="CAP-249"></a>**CAP-249: links labeled by title, not by path** · proposed · Every link's label is the item's ID and title or the document's title, never a path: the labels left from the retired path-label rule, such as "Index entry: [capabilities/README.md]", are relabeled. *Implements* [FEA-057: documentation organized by semantic role](../features/FEA-057.md).
  - **Current**: met (`update_doc_titles.py`, mbse-basis#45, and each repository's pass).
- <a id="CAP-250"></a>**CAP-250: decision tags made readable** · proposed · A decision cited by the number it had in a drained log, such as "(object identity 100)", is made legible: a link to the item that holds it, or a statement of what the number refers to. *Implements* [FEA-057: documentation organized by semantic role](../features/FEA-057.md).
  - **Current**: not met; not yet scheduled (the user, 2026-11-01: leave the decision tags for now).
- <a id="CAP-252"></a>**[CAP-252: script generates a standard scaffold for new MBSE-adjacent repositories](CAP-252.md)** · proposed · `polyrepo.py new <dir> --package <Area.Name> [--npm <name>]` creates a new repository beside the others, from templates kept in mbse-basis, its starting set already passing the link checks and its suites. *Implements* [FEA-057: documentation organized by semantic role](../features/FEA-057.md). *Relates to* [PRI-041: a new repository starts in the conventions](../PRINCIPLES.md#PRI-041).
  - **Current**: met (checked on mbse-basis' branch CAP-252: `scripts/test_scaffold.py`, and a scaffold of mbse-example).
- <a id="CAP-303"></a>**[CAP-303: mbse-expressions' tutorials, from domains and trivial expressions up](CAP-303.md)** · proposed ·
  mbse-expressions' tutorials, in Python and TypeScript, teach how values, their domains and each language's
  expressions are modeled, from one literal up, before constraints, each step a case run in both languages.
  *Implements* [FEA-057: documentation organized by semantic role](../features/FEA-057.md). *Relates to* [FEA-024: expressions as data](../features/FEA-024.md).
  - **Current**: met in mbse-expressions 0.10.0 (checked on mbse-expressions' branch `release-0.10.0` at 17d8572, on
    mbse-schemas 0.26.10: both gates at 100% in both languages, TypeScript on Node 22, 24 and 26; the corpora
    byte-identical; every tutorial re-executed, its outputs identical).

### Program models

- <a id="CAP-036"></a>**[CAP-036: complete kinds for Python, TypeScript and C and C++](CAP-036.md)** · proposed · Python's, TypeScript's and C
  and C++'s program models have complete kinds, built and printed. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008). *Relates to*
  [CAP-337: the preprocessor not merged into the language's syntax tree](CAP-337.md).
  - **Current** (main, v0.3.28): met.
- <a id="CAP-063"></a>**[CAP-063: complete kinds for Verilog and SystemVerilog](CAP-063.md)** · proposed · Verilog's and SystemVerilog's program models have complete kinds, built
  and printed. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008). *Relates to* [CAP-337: the preprocessor not merged into the language's syntax tree](CAP-337.md).
  - **Current** (main, v0.3.28): met.
- <a id="CAP-026"></a>**[CAP-026: Python, TypeScript and C and C++ read as written](CAP-026.md)** · adopted · Source code transpilers read
  Python, TypeScript and C and C++ source as written, semantically incorrect code included, through a pinned parser
  (tree-sitter, a practical choice at the time) whose gaps are corrected on the tree. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008).
  *Applies* [PRI-002: any schemas preserve source data, don't lose it](../PRINCIPLES.md#PRI-002).
  - **Current** (main, v0.3.28): met.
- <a id="CAP-062"></a>**[CAP-062: Verilog and SystemVerilog read as written](CAP-062.md)** · proposed · Verilog and SystemVerilog source is read as written, semantically incorrect code included,
  through slang. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008).
  - **Current** (main, v0.3.28): met.
- <a id="CAP-044"></a>**[CAP-044: Verilog and SystemVerilog read by slang](CAP-044.md)** · proposed · Verilog and SystemVerilog source is read
  by its reference front end, slang, rather than tree-sitter. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008).
  - **Current** (main, v0.3.28): met.
- <a id="CAP-066"></a>**CAP-066: Python read by CPython's ast** · proposed · Python source is read by its reference front end, CPython's `ast`, rather than
  tree-sitter. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008).
  - **Current**: not met: read through tree-sitter.
- <a id="CAP-067"></a>**CAP-067: TypeScript read by the TypeScript compiler API** · proposed · TypeScript and JavaScript source is read by their reference front end, the
  TypeScript compiler API, rather than tree-sitter. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008).
  - **Current**: not met: read through tree-sitter.
- <a id="CAP-068"></a>**[CAP-068: C and C++ read by Clang](CAP-068.md)** · proposed · C and C++ source is read by its reference front end, Clang, rather than tree-sitter. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008).
  - **Current**: not met: read through tree-sitter.
- <a id="CAP-037"></a>**[CAP-037: Python and TypeScript trees as faithful as the reference front end's](CAP-037.md)** · proposed · Python and
  TypeScript program models read source as faithfully as the language's reference front end reads correct code: their
  trees are checked against that front end's wherever it reads the code. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008).
  - **Current** (main, v0.3.28): met on the conformance sources (PYPRS-01 against CPython's `ast`, TSPRS-01 against
    typescript-estree).
- <a id="CAP-064"></a>**CAP-064: C and C++ trees as faithful as the reference front end's** · proposed · C and C++ program models read source as faithfully as Clang reads correct
  code, their trees checked against its. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008).
  - **Current**: not met: C and C++ have no oracle yet.
- <a id="CAP-065"></a>**CAP-065: Verilog and SystemVerilog trees as faithful as the reference front end's** · proposed · Verilog and SystemVerilog program models read source as faithfully as
  slang reads correct code, their trees checked against its. *Implements* [FEA-008: expressive program models](../features/README.md#FEA-008).
  - **Current**: to assess.
- <a id="CAP-038"></a>**[CAP-038: every construct of Python's standards](CAP-038.md)** · proposed · Python's program model reads every
  construct of Python's standards, and locates an error where the text goes wrong. *Implements* [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current**: not met: tree-sitter-python 0.25 lags Python 3.11 and later, and its errors are located where recovery
    starts.
- <a id="CAP-092"></a>**[CAP-092: every construct of TypeScript's standards](CAP-092.md)** · proposed · TypeScript's and JavaScript's
  program model reads every construct of their standards, and locates an error where the text goes wrong. *Implements*
  [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current**: not met: tree-sitter-typescript 0.23 lags TypeScript 4.7 and later.
- <a id="CAP-093"></a>**[CAP-093: every construct of C's and C++'s standards](CAP-093.md)** · proposed · C's and C++'s program model
  reads every construct of their standards, and locates an error where the text goes wrong. *Implements* [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current**: not met: tree-sitter-cpp 0.23 lags C++23 and C++26.
- <a id="CAP-094"></a>**[CAP-094: every construct of Verilog's and SystemVerilog's standards](CAP-094.md)** · proposed · Verilog's and
  SystemVerilog's program model reads every construct of IEEE 1364 and IEEE 1800, and locates an error where the text
  goes wrong. *Implements* [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current** (main, v0.3.28): met.

- <a id="CAP-084"></a>**[CAP-084: program trees as data](CAP-084.md)** · proposed · Programs are complete abstract syntax trees, plain objects of kinds in categories, validated by
  path and written and read as data, with the traversals and fluent builders every language shares. *Implements* [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current** (main, v0.3.28): met.
- <a id="CAP-085"></a>**[CAP-085: standards record availability](CAP-085.md)** · proposed · Every kind and feature records the standards that have it, so that a standard checks a tree
  against what it lacks, by path. *Implements* [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current** (main, v0.3.28): met.
- <a id="CAP-086"></a>**[CAP-086: programs printed](CAP-086.md)** · proposed · Each language's trees print in one fixed layout, parenthesized by precedence, so that printing then
  parsing gives the same tree. *Implements* [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current** (main, v0.3.28): met for Ccpp, Python, TypeScript and Verilog.
- <a id="CAP-087"></a>**[CAP-087: definitions resolve names](CAP-087.md)** · proposed · Each language's definitions read a tree into the entities and scopes it declares, and resolve a
  name from a syntax node, by the language's own scoping rules. *Implements* [FEA-008: expressive program models](../features/FEA-008.md).
  - **Current** (main, v0.3.28): met for Ccpp, Python, TypeScript and Verilog.
- <a id="CAP-337"></a>**[CAP-337: the preprocessor not merged into the language's syntax tree](CAP-337.md)** · proposed · C's and C++'s
  preprocessing directives and Verilog's and SystemVerilog's compiler directives are modeled apart from the language's
  syntax tree, as their standards define two separate languages over tokens: by parametric schemas if they are
  sufficient, which is preferable, as the user decided, else by a syntax tree of their own. Until
  it is met, the current model, in which a conditional directive is a syntax node of the language's syntax tree whose
  branches hold whole items or statements, stays as it is and is not extended, as the user decided. *Implements*
  [FEA-008: expressive program models](../features/FEA-008.md). *Relates to* [CAP-036: complete kinds for Python, TypeScript and C and C++](CAP-036.md), [CAP-063: complete kinds for Verilog and SystemVerilog](CAP-063.md).
  - **Current**: not met.

### Code generation and the model trace

- <a id="CAP-027"></a>**[CAP-027: Python3 source generated from schemas](CAP-027.md)** · proposed · MBSE can generate Python3
  source code from schema models: their types, as dataclasses and type aliases. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md),
  [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  [PRI-015: concrete references are programmatic](../PRINCIPLES.md#PRI-015) depends on it: typed bindings are how code refers to model elements by reference.
  - **Current**: met (mbse-codegen-python's `Types`).
- <a id="CAP-045"></a>**CAP-045: TypeScript5 source generated from schemas** · proposed · MBSE can generate TypeScript5
  source code from schema models. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-046"></a>**CAP-046: generated Python3 bound to its schemas** · proposed · Classes generated in Python3 are bound to their schemas (mbse-schemas' `Bindings`), so that they serialize,
  validate and are queried as a store's objects. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-047"></a>**CAP-047: parametric schemas as Python3 generics** · proposed · A parametric schema generates a Python3 generic: its value parameters as PEP 695 type parameters bounded by
  their types (`class Matrix[rows: int, cols: int]`), an application with `Literal` arguments. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-048"></a>**CAP-048: terms in generated Python3** · proposed · A width, an index domain or an argument that is a term is written in generated Python3. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: blocked: terms are written by [CAP-051: Python3 source from expression models](#CAP-051).
- <a id="CAP-049"></a>**CAP-049: type parameters in Python3** · proposed · A schema's type parameters generate a generic Python3 class (`class Box[T]`). *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: blocked: mbse-schemas has no type parameters.
- <a id="CAP-051"></a>**CAP-051: Python3 source from expression models** · proposed · MBSE can generate Python3 source code from expression models. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-052"></a>**CAP-052: Python3 source from pattern models** · proposed · MBSE can generate Python3 source code from pattern models. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-053"></a>**CAP-053: C and C++ source from schema models** · proposed · MBSE can generate C and C++ source code from schema models. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-054"></a>**CAP-054: Verilog and SystemVerilog source from schema models** · proposed · MBSE can generate Verilog and SystemVerilog source code from schema models. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-055"></a>**CAP-055: generated TypeScript5 bound to its schemas** · proposed · Classes generated in TypeScript5 are bound to their schemas, so that they
  serialize, validate and are queried as a store's objects. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-056"></a>**CAP-056: parametric schemas as TypeScript5 generics** · proposed · A parametric schema generates a TypeScript5 generic, its parameters as type
  parameters and an application with literal type arguments. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-057"></a>**CAP-057: terms in generated TypeScript5** · proposed · A width, an index domain or an argument that is a term is written in generated TypeScript5. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: blocked: terms are written by [CAP-060: TypeScript5 source from expression models](#CAP-060).
- <a id="CAP-058"></a>**CAP-058: type parameters in TypeScript5** · proposed · A schema's type parameters generate a generic TypeScript5 class (`class Box<T>`). *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: blocked: mbse-schemas has no type parameters.
- <a id="CAP-059"></a>**CAP-059: schemas round-trip through TypeScript5** · proposed · MBSE can round-trip schema models through TypeScript5 source: schemas to
  source and back give the same schemas, and source to schemas and back the same source, given the same decisions. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-060"></a>**CAP-060: TypeScript5 source from expression models** · proposed · MBSE can generate TypeScript5 source code from expression models. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-061"></a>**CAP-061: TypeScript5 source from pattern models** · proposed · MBSE can generate TypeScript5 source code from pattern models. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current**: not met.
- <a id="CAP-088"></a>**[CAP-088: TypeScript transpiled to Python](CAP-088.md)** · proposed · A TypeScript program's tree is translated into a Python module's, covering the subset ordinary code
  is written with, and refusing by path what it does not cover. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md).
  - **Current** (main, v0.3.28): met.
- <a id="CAP-089"></a>**[CAP-089: Python expressions bridged to Python source](CAP-089.md)** · proposed · The Python dialect's terms and Python syntax nodes map into each other, so that a
  constraint stored as data becomes Python code and Python code a constraint. *Implements* [FEA-022: code generation](../features/README.md#FEA-022).
  - **Current** (main, v0.3.28): met.
- <a id="CAP-090"></a>**[CAP-090: SystemVerilog expressions bridged to Verilog source](CAP-090.md)** · proposed · The SystemVerilog dialect's terms and Verilog syntax nodes map into each other:
  a constraint becomes a function, a `constraint` block or an assertion, and back. *Implements* [FEA-022: code generation](../features/README.md#FEA-022).
  - **Current** (main, v0.3.28): met.
- <a id="CAP-091"></a>**[CAP-091: Ccpp expressions bridged to C and C++ source](CAP-091.md)** · proposed · The Ccpp dialect's terms and Ccpp syntax nodes map into each other, as Python's and
  SystemVerilog's bridges do. *Implements* [FEA-022: code generation](../features/README.md#FEA-022).
  - **Current**: not met.
- <a id="CAP-039"></a>**[CAP-039: schemas round-trip through Python3](CAP-039.md)** · proposed · MBSE can round-trip schema
  models through Python3 source: schemas to source and back give the same schemas, and source to schemas and back the
  same source, given the same decisions. *Implements* [FEA-022: code generation](../features/README.md#FEA-022), [FEA-017: AI in the loop via the model trace](../features/README.md#FEA-017), [FEA-018: humans in the loop via the model trace](../features/README.md#FEA-018).
  - **Current**: met for schemas' types (mbse-codegen-python's `Types`: the round trips are laws, tested both ways).

- <a id="CAP-162"></a>**[CAP-162: Python dataclasses translated to and from schemas](CAP-162.md)** · proposed · Python dataclasses are read as the schemas they describe, in an install, and schemas written back as dataclasses, through `ast` trees. *Implements* [FEA-022: code generation](../features/README.md#FEA-022).
  - **Current**: met since mbse-schemas 0.1.0, Python only; built through an install since 0.23.0 (checked in the
    code at 0.26.4: `Adapters/Dataclasses.py`).
### Wire format

- <a id="CAP-069"></a>**[CAP-069: wire format shorthand (scalars)](CAP-069.md)** · adopted · "in the scalar case of a `Schemas.OfAny` that represents a specific
  scalar (such as `Schemas.OfScalar` -> `Schemas.OfInt`) the wire format may omit the implied union wrapper(s) e.g.
  `1` instead of `{ "scalar": { "int": 1 } }` provided the written form unambiguously aligns with the schema (e.g.
  `scalar` -> `int`) and the reader must tolerate this optionality of representation": from `OfAny` through `OfScalar`
  to `OfInt`, up to two wrapper levels ("Yes, if you start with `OfAny` then go through `OfScalar` then `OfInt` you
  get up to 2 wrapper levels"). The unrestricted case is [CAP-071: unrestricted OfAny serializes with 1-level tag](#CAP-071). *Implements* [FEA-006: persistence](../features/README.md#FEA-006), [FEA-032: schema loading and wire alignment](../features/FEA-032.md); applies
  [PRI-025: never guess the schema](../PRINCIPLES.md#PRI-025) and [PRI-026: serialization through the visitor protocol](../PRINCIPLES.md#PRI-026).
  - **Current**: met in mbse-schemas 0.26.3 (checked in the code of both languages, and by the ANY suite: wrapped by
    kind and schema, bare only where one of the restriction's schemas takes the plain form).
- <a id="CAP-070"></a>**[CAP-070: wire format shorthand (containers)](CAP-070.md)** · adopted · "in the container case of a `Schemas.OfAny` that represents a
  specific container (e.g. `Schemas.OfContainer`) the wire format may omit the implied union wrapper
  `[ "dog", "cat", "mouse" ]` instead of `{ "container": [ "dog", "cat", "mouse" ] }` and the reader must tolerate this
  optionality of representation". *Implements* [FEA-006: persistence](../features/README.md#FEA-006), [FEA-032: schema loading and wire alignment](../features/FEA-032.md); applies
  [PRI-025: never guess the schema](../PRINCIPLES.md#PRI-025) and [PRI-026: serialization through the visitor protocol](../PRINCIPLES.md#PRI-026).
  - **Current**: met in mbse-schemas 0.26.3 (checked in the code of both languages: `{"container": [...]}`, bare where
    the restriction's one container schema takes the plain form).
- <a id="CAP-071"></a>**[CAP-071: unrestricted OfAny serializes with 1-level tag](CAP-071.md)** · adopted · An unrestricted
  `OfAny`'s value is written tagged by one level, its basic scalar's tag or its schema's registered name (`{"int": 1}`,
  `{"crm.Phone": {...}}`), and read back only so tagged. Accepting untagged plain data is
  [CAP-170: unrestricted OfAny also accepts and roundtrips untagged plain data](#CAP-170).
  *Implements* [FEA-006: persistence](../features/README.md#FEA-006), [FEA-032: schema loading and wire alignment](../features/FEA-032.md).
  - **Current**: met since before mbse-schemas 0.20.0, the first tagged release holding it (built with "`OfAny`
    returns"); checked in the code at 0.26.4 (`Plain.py`'s `_any_value` and `_decode_any`, `Plain.ts`'s `anyValue` and
    `decodeAny`).
- <a id="CAP-170"></a>**[CAP-170: unrestricted OfAny also accepts and roundtrips untagged plain data](CAP-170.md)** · adopted · An
  unrestricted `OfAny` may also hold any plain data, untagged, and writes it back as read, the one-level tag of
  [CAP-071: unrestricted OfAny serializes with 1-level tag](#CAP-071) legal but no longer required. *Implements* [FEA-032: schema loading and wire alignment](../features/FEA-032.md); *relates to*
  [FEA-020: refinable models](../features/FEA-020.md), [QUA-002: open-world models](../QUALITIES.md#QUA-002).
  - **Current**: not met.
### Interaction models

- <a id="CAP-028"></a>**CAP-028: layered interaction models** · proposed · Interaction models layer functional behavior. *Implements* [FEA-009: layered interaction models](../features/README.md#FEA-009).
  - **Current**: not met.
- <a id="CAP-041"></a>**CAP-041: every kind of participant** · proposed · Interaction models cover each kind of participant (system, hardware,
  firmware, software, device, user, community, cloud resource, agent) and the interfaces between them. *Implements*
  [FEA-010: system behavior](../features/README.md#FEA-010) to [FEA-016: community behavior](../features/README.md#FEA-016).
  - **Current**: no kind covered.
- <a id="CAP-182"></a>**[CAP-182: modeling system structure as containers, axes and containment](CAP-182.md)** · proposed · A
  system's structure is modeled as containers that contain one another hard or soft, and axes that orient soft
  containers. *Implements* [FEA-009: layered interaction models](../features/FEA-009.md). *Relates to* [CAP-028: layered interaction models](#CAP-028), [CAP-041: every kind of participant](#CAP-041).
  - **Current**: met in mbse-sysarch 0.1.0, Python only (checked in the code at 0.1.0: `Structure`; the STR and CHK suites).
- <a id="CAP-183"></a>**[CAP-183: modeling system interactions as modules, interfaces, ports, implementations, instances and channels](CAP-183.md)** · proposed · A
  system's interactions are modeled as modules with interfaces and ports, implemented by instances of other modules
  cooperating over channels that carry messages of one schema. *Implements* [FEA-009: layered interaction models](../features/FEA-009.md). *Relates to*
  [CAP-028: layered interaction models](#CAP-028), [CAP-041: every kind of participant](#CAP-041), [CAP-182: modeling system structure as containers, axes and containment](CAP-182.md).
  - **Current**: met in mbse-sysarch 0.1.0, Python only (checked in the code at 0.1.0: `Interactions`; the INT, CHK and SER suites).
- <a id="CAP-204"></a>**[CAP-204: cost estimates of a declared work metric over patterns of system architecture activity](CAP-204.md)** · adopted · A system architecture declares a work metric, and cost estimates of it are associated with patterns of its activity. *Implements* [FEA-009: layered interaction models](../features/FEA-009.md). *Relates to* [CAP-182: modeling system structure as containers, axes and containment](CAP-182.md), [CAP-183: modeling system interactions as modules, interfaces, ports, implementations, instances and channels](CAP-183.md).
  - **Current**: not met.

### Schema-driven visualization and editing

Each capability's specification is in its own detail file, linked from the ID. **Current** for these is as recorded
before they moved here; each is to assess against mbse-rest, mbse-react, mbse-dynamodb and mbse-demo-apps.

- <a id="CAP-001"></a>**[CAP-001: no-code index view](CAP-001.md)** · adopted · Services and UI
  present a useful and usable index site driven exclusively by the schema. *Implements* [FEA-001: schema-driven UI](../features/FEA-001.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-218"></a>**[CAP-218: low-code custom views](CAP-218.md)** · proposed · Services and UI are extended gracefully by schema-aware code a developer provides. *Implements* [FEA-001: schema-driven UI](../features/FEA-001.md).
  - **Current**: not met.
- <a id="CAP-002"></a>**[CAP-002: named schema list](CAP-002.md)** · adopted · An endpoint returns
  every named schema. *Implements* [FEA-003: no-code logical views](../features/FEA-003.md).
  - **Current**: met in mbse-rest's main, by a snapshot's schemas transaction, which holds every named schema; under
    [CAP-290: a service's store stacked, with no snapshot](CAP-290.md), by the install transactions that made them
    ([As built](CAP-002.md#as-built)).
- <a id="CAP-003"></a>**[CAP-003: schema inspector](CAP-003.md)** · adopted · Given a schema's name,
  the UI obtains its full detail, unnamed schemas defined inline and named ones referenced. *Implements* [FEA-003: no-code logical views](../features/FEA-003.md).
  - **Current**: blocked: mbse-schemas cannot yet write one schema object as a document.
- <a id="CAP-004"></a>**[CAP-004: logical view templates](CAP-004.md)** · superseded by [CAP-323: logical views on the client, over the Store](#CAP-323) · An endpoint
  returns, for every logical view kind, a mutation-query template whose symbols the UI gives each a schema or a
  reference. *Implements* [FEA-003: no-code logical views](../features/FEA-003.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-012"></a>**[CAP-012: logical view endpoints](CAP-012.md)** · superseded by [CAP-323: logical views on the client, over the Store](#CAP-323) · One endpoint per
  logical view kind, taking a template with its symbols given and returning a stream of frames. *Implements* [FEA-003: no-code logical views](../features/FEA-003.md), [FEA-045: a Python, FastAPI and DynamoDB service stack](../features/FEA-045.md).
  - **Current**: to assess.
- <a id="CAP-323"></a>**CAP-323: logical views on the client, over the Store** · proposed · Logical views are read on
  the client side, in mbse-diagrams, by the latest Store API, `store.transduce` over a store layered on mbse-rest, so
  that a logical view reads as any client reads, over any layer below; mbse-rest serves a store and no logical view
  endpoint. As the user decided (2026-11-29): "The fundamental issue is that `mbse-rest` has been redefined. It
  formerly included logical view endpoints built on top of an older Store api. Logical view functionality should be
  relocated to the client side of `mbse-diagrams` on top of the latest Store api which can be layered on top of
  mbse-rest". In mbse-diagrams, in Python and TypeScript. *Implements* [FEA-003: no-code logical views](../features/FEA-003.md).
  *Relates to* [CAP-290: a service's store stacked, with no snapshot](CAP-290.md).
  A logical view is decoupled code ([CAP-318: support for decoupled code](#CAP-318)): it reads an object's properties
  from the frames that a transaction gives back, and an include term fetches them into each frame
  ([CAP-324: include and exclude terms](CAP-324.md)).
  - **Current**: not met. mbse-rest 0.6.1 serves the logical view endpoints, read through the store in memory, which
    answer nothing over a store kept in DynamoDB.
- <a id="CAP-005"></a>**[CAP-005: label and summary view](CAP-005.md)** · adopted · Logical view as label and summary: the
  minimum-sized view of an object or a relation entry. *Implements* [FEA-003: no-code logical views](../features/FEA-003.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-006"></a>**[CAP-006: chip view](CAP-006.md)** · adopted · Logical view as chip: a medium-sized,
  abbreviated view of an object or a relation entry. *Implements* [FEA-003: no-code logical views](../features/FEA-003.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-007"></a>**[CAP-007: detail view](CAP-007.md)** · adopted · Logical view of an object as detail: every
  schema-defined property and adjacency. *Implements* [FEA-003: no-code logical views](../features/FEA-003.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-008"></a>**[CAP-008: adjacency as a list of chips](CAP-008.md)** · adopted · Logical view of an adjacency as a list of
  chips: the immediate adjacencies of an object through one named adjacency. *Implements* [FEA-003: no-code logical views](../features/FEA-003.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-009"></a>**[CAP-009: schema browser](CAP-009.md)** · adopted · A section per named app
  schema, with a scrollable list of object chips. *Implements* [FEA-004: index site browser views](../features/FEA-004.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-010"></a>**[CAP-010: object browser](CAP-010.md)** · adopted · A section per directory,
  with the chips of the objects its singleton holds. *Implements* [FEA-004: index site browser views](../features/FEA-004.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-011"></a>**[CAP-011: relation browser](CAP-011.md)** · adopted · A section per relation
  entry, its properties' chip aside its linked objects' chips. *Implements* [FEA-004: index site browser views](../features/FEA-004.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-017"></a>**[CAP-017: object inspector](CAP-017.md)** · adopted · A shared panel showing
  the detail view of whatever object a gesture picks. *Implements* [FEA-005: inspector views](../features/FEA-005.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: complete (mbse-react, M3; editing added by [CAP-014: properties as markdown](CAP-014.md)).
- <a id="CAP-018"></a>**[CAP-018: adjacency inspector](CAP-018.md)** · adopted · Viewing and editing an
  entry and its outbound object, extant or proposed. *Implements* [FEA-005: inspector views](../features/FEA-005.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-019"></a>**[CAP-019: adjacencies at the end of a detail](CAP-019.md)** · adopted · Adjacencies at the end of a detail, each
  entry previewed as one chip. *Implements* [FEA-005: inspector views](../features/FEA-005.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-020"></a>**[CAP-020: provenance display](CAP-020.md)** · adopted · Who created an object,
  and when it was created and last modified. *Implements* [FEA-005: inspector views](../features/FEA-005.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-021"></a>**[CAP-021: lists ordered by creation](CAP-021.md)** · adopted · Adjacency lists ordered by creation where
  provenance is present. *Implements* [FEA-005: inspector views](../features/FEA-005.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-023"></a>**[CAP-023: relation inspector, read-only](CAP-023.md)** · adopted · The object inspector of
  one object among its siblings, stepping to the previous or next. *Implements* [FEA-005: inspector views](../features/FEA-005.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-209"></a>**[CAP-209: every property kind edited in the inspector](CAP-209.md)** · proposed · Every kind of property a schema declares is edited in the object inspector. *Implements* [FEA-005: inspector views](../features/FEA-005.md). *Relates to* [CAP-017: object inspector](CAP-017.md), [FEA-007: property kinds](../features/FEA-007.md).
  - **Current**: not met.
- <a id="CAP-210"></a>**[CAP-210: relation entries created, edited and removed in the relation inspector](CAP-210.md)** · proposed · Relation entries are created, edited and removed in the relation inspector. *Implements* [FEA-005: inspector views](../features/FEA-005.md). *Relates to* [CAP-023: relation inspector, read-only](CAP-023.md).
  - **Current**: not met.
- <a id="CAP-013"></a>**[CAP-013: an in-memory store journaled to DynamoDB](CAP-013.md)** · superseded by
  [CAP-289: journals kept in DynamoDB](#CAP-289) · An in-memory store journaled to DynamoDB, with occasional snapshots,
  replayed at startup. It is refined by a journal kept in DynamoDB, with no snapshot, below the service's store
  ([CAP-290: a service's store stacked, with no snapshot](CAP-290.md)). *Implements* [FEA-006: persistence](../features/FEA-006.md), [FEA-045: a Python, FastAPI and DynamoDB service stack](../features/FEA-045.md).
- <a id="CAP-176"></a>**[CAP-176: a transaction's changes held in builders and mutation frames until committed](CAP-176.md)** · adopted · A
  transaction's changes are held in builders and mutation frames until it commits, so that one refused or failed
  leaves nothing to undo; where a persistence stack journals, it commits once the journal accepts it. *Implements* [FEA-006: persistence](../features/FEA-006.md). *Relates to*
  [CAP-290: a service's store stacked, with no snapshot](CAP-290.md).
  - **Current**: not met (checked in mbse-rest's code on main: `Service._commit` commits, then journals).
- <a id="CAP-199"></a>**[CAP-199: journals as queryable stores (mbse-journals)](CAP-199.md)** · **[NEVER]** · A journal is not an extension of a store: "Journal is not an extension of Store, and never has been", as the user marks it. A journal is data, built without a store, and a store's data knows nothing about journals ([the journals proposal](../../proposals/JOURNALS.md#decided)). *Implements* [FEA-006: persistence](../features/FEA-006.md). *Relates to* [CAP-129: journals replayed by execution](CAP-129.md), [CAP-077: changes explained across runs](CAP-077.md).
  - **Current**: [NEVER]. mbse-journals 0.2.0 built journals kept in a store, which is to be undone.
- <a id="CAP-273"></a>**CAP-273: journals in memory and in local files** · proposed · A journal is kept in memory, and
  in a local file, in mbse-journals, in Python and TypeScript. *Implements* [FEA-006: persistence](../features/FEA-006.md).
  - **Current**: not met.
- <a id="CAP-274"></a>**CAP-274: journals sent and received** · proposed · A journal's transactions are sent from a
  store and received into one, as a stream, through sender and receiver endpoints, in mbse-journals, in Python and
  TypeScript. *Implements* [FEA-006: persistence](../features/FEA-006.md).
  - **Current**: not met.
- <a id="CAP-275"></a>**CAP-275: two stores' difference as a journal transaction** · proposed · The difference between
  two stores is written as a journal transaction that, applied to the first, makes it the second, in mbse-journals, in
  Python and TypeScript. *Implements* [FEA-006: persistence](../features/FEA-006.md). *Relates to*
  [CAP-077: changes explained across runs](CAP-077.md).
  - **Current**: not met.
- <a id="CAP-288"></a>**CAP-288: the journal storage interface** · proposed · A backend is reached through the store
  interface ([FEA-028: one Store interface, lazy by default](../features/FEA-028.md)): a backend is a store over its database, which interprets each
  transaction within a database transaction, which orders them, and gives each follower each transaction it commits
  as a one-transaction journal; mbse-schemas' suites BLW and CHG, run over each backend, are its conformance, in Python
  and TypeScript, as [the journal storage proposal](../../proposals/JOURNAL-STORAGE.md) states. *Implements* [FEA-006: persistence](../features/FEA-006.md).
  - **Current**: met by mbse-dynamodb 0.3.0 (checked in its main at 0b910bf: suite BLW over it, against moto, at 100%
    coverage; its DynamoDB Local cases not run) and by mbse-rest 0.3.1 (checked in its main at 4e042a8: suite BLW
    through its client, whole, in Python and TypeScript).
- <a id="CAP-289"></a>**CAP-289: journals kept in DynamoDB** · proposed · A journal is kept in DynamoDB, meeting the
  journal storage interface (CAP-288), with an index of each object's values and entries kept current from it, from
  which a store reads one object, and no snapshot, in mbse-dynamodb. *Implements* [FEA-006: persistence](../features/FEA-006.md), [FEA-045: a Python, FastAPI and DynamoDB service stack](../features/FEA-045.md). *Refines* [CAP-013: an in-memory store journaled to DynamoDB](CAP-013.md).
  - **Current**: met in mbse-dynamodb 0.3.0 (checked in its main at 0b910bf: the store's record kept as plain
    `Changes.Transaction`s keyed by id, mbse-schemas' BLW over it, at 100% coverage, against moto; its DynamoDB Local
    cases not run).
- <a id="CAP-290"></a>**[CAP-290: a service's store stacked, with no snapshot](CAP-290.md)** · adopted · mbse-rest's service serves a
  store given a store below, a database's, and persists by its journal alone: no snapshot is taken or read, and a
  client is sent a store's schemas as the install transactions that made them; its client implements every method of
  the store interface, in mbse-rest. *Implements* [FEA-006: persistence](../features/FEA-006.md), [FEA-045: a Python, FastAPI and DynamoDB service stack](../features/FEA-045.md).
  - **Current**: met in mbse-rest 0.3.1 (checked in its main at 4e042a8: mbse-schemas' BLW passes through its client,
    whole, in Python and TypeScript; the service over a store kept in DynamoDB, under moto, in mbse-dynamodb's main at
    0b910bf).
- <a id="CAP-291"></a>**CAP-291: journals kept in MongoDB** · proposed · A journal is kept in MongoDB, self-hosted or
  managed, meeting the journal storage interface (CAP-288), with an index of each object's values and entries, in a new
  repository mbse-mongodb. *Implements* [FEA-006: persistence](../features/FEA-006.md). *Relates to* [CAP-220: persistence in other NoSQL stores](CAP-220.md).
  - **Current**: not met.
- <a id="CAP-200"></a>**[CAP-200: journals persisted to AWS S3](CAP-200.md)** · proposed · A journal is persisted in AWS S3, by a new repository mbse-s3. *Implements* [FEA-006: persistence](../features/FEA-006.md). *Relates to* [CAP-199: journals as queryable stores (mbse-journals)](CAP-199.md), [CAP-289: journals kept in DynamoDB](#CAP-289).
  - **Current**: not met.
- <a id="CAP-202"></a>**[CAP-202: journals persisted to MySQL](CAP-202.md)** · proposed · A journal is persisted in MySQL, by a new repository mbse-mysql. *Implements* [FEA-006: persistence](../features/FEA-006.md). *Relates to* [CAP-199: journals as queryable stores (mbse-journals)](CAP-199.md), [CAP-289: journals kept in DynamoDB](#CAP-289).
  - **Current**: not met.
- <a id="CAP-208"></a>**[CAP-208: a store initialized from its app's schemas](CAP-208.md)** · proposed · An app's store, and the database it persists to, is initialized from the app's schemas. *Implements* [FEA-006: persistence](../features/FEA-006.md).
  - **Current**: not met.
- <a id="CAP-220"></a>**[CAP-220: persistence in other NoSQL stores](CAP-220.md)** · proposed · A store persists in NoSQL stores besides DynamoDB. *Implements* [FEA-006: persistence](../features/FEA-006.md). *Relates to* [CAP-202: journals persisted to MySQL](CAP-202.md), [CAP-289: journals kept in DynamoDB](#CAP-289).
  - **Current**: not met.
- <a id="CAP-014"></a>**[CAP-014: properties as markdown](CAP-014.md)** · adopted · Object properties as markdown, viewed and
  edited in the inspector. *Implements* [FEA-007: property kinds](../features/FEA-007.md).
  - **Current**: to assess.
- <a id="CAP-022"></a>**[CAP-022: booleans as checkboxes](CAP-022.md)** · adopted · Boolean properties as checkboxes.
  *Implements* [FEA-007: property kinds](../features/FEA-007.md), [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md).
  - **Current**: to assess.
- <a id="CAP-015"></a>**[CAP-015: transaction provenance](CAP-015.md)** · adopted · Services keep a
  record of each transaction that writes, as mbse-schemas' `Provenance` module defines it. *Implements* [FEA-007: property kinds](../features/FEA-007.md).
  - **Current**: to assess.
- <a id="CAP-177"></a>**[CAP-177: sessions and identities from a validated token](CAP-177.md)** · proposed · A service
  writes into each transaction the session and identity a validated token gives, never one it is configured with or
  a client names. *Implements* [FEA-007: property kinds](../features/FEA-007.md). *Relates to* [CAP-015: transaction provenance](CAP-015.md), [CAP-191: private tenancy, behind login with sessions](CAP-191.md).
  - **Current**: not met (checked in mbse-rest's code on main: `MBSE_REST_USER`, the `x-mbse-session` header).

### Demo apps

- <a id="CAP-207"></a>**[CAP-207: a work-tracking demo app](CAP-207.md)** · proposed · A demo app tracks work: projects, features, capabilities, results and tasks, with comments and schedules. *Implements* [FEA-044: demo apps](../features/FEA-044.md).
  - **Current**: met (checked in mbse-demo-apps' main at 34ad26f: the WorkTracker's schemas and seed, whose 12 tests pass).

### Content management dialect

- <a id="CAP-016"></a>**[CAP-016: comments](CAP-016.md)** · adopted · Comments, as data in an app's schema,
  shown and posted through general, schema-driven capabilities. *Implements* [FEA-047: content management dialect](../features/FEA-047.md).
  - **Current**: to assess.
- <a id="CAP-211"></a>**[CAP-211: text as words, phrases, paragraphs and documents](CAP-211.md)** · proposed · Text is modeled as words, phrases, paragraphs and documents, dialects of a new repository mbse-domains, and the object detail shows each as its kind calls for. *Implements* [FEA-047: content management dialect](../features/FEA-047.md). *Relates to* [CAP-014: properties as markdown](CAP-014.md).
  - **Current**: not met.

### Date/time dialect

- <a id="CAP-212"></a>**[CAP-212: dates, times, durations and intervals in ISO 8601](CAP-212.md)** · proposed · Dates, times, durations and intervals are modeled as ISO 8601 dialects of mbse-domains, each keeping its text as written, its validation errors, and the value it encodes. *Implements* [FEA-048: date/time dialect](../features/FEA-048.md). *Relates to* [CAP-134: transactions recorded with provenance](CAP-134.md), [CAP-211: text as words, phrases, paragraphs and documents](CAP-211.md).
  - **Current**: not met.

### No-code secure services

- <a id="CAP-184"></a>**[CAP-184: schema revisions numbered `<migration>.<revision>`](CAP-184.md)** · proposed · An app's schemas are revised under numbers of the form `<migration>.<revision>`. *Implements* [FEA-038: no-code secure services](../features/FEA-038.md).
  - **Current**: not met.
- <a id="CAP-185"></a>**[CAP-185: secure server setup with credentials from the service's environment](CAP-185.md)** · proposed · A service's server is set up securely, with credentials given in the service's environment. *Implements* [FEA-038: no-code secure services](../features/FEA-038.md).
  - **Current**: not met.
- <a id="CAP-186"></a>**[CAP-186: a Docker Ubuntu image build](CAP-186.md)** · proposed · A service is built as a Docker image on Ubuntu. *Implements* [FEA-038: no-code secure services](../features/FEA-038.md).
  - **Current**: not met.

### Search, sort and filter in browser views

- <a id="CAP-187"></a>**[CAP-187: exact property match in the browser](CAP-187.md)** · proposed · A browser view is filtered, in the browser, by a text match of a whole property value of its target objects. *Implements* [FEA-039: search, sort and filter in browser views](../features/FEA-039.md).
  - **Current**: not met.
- <a id="CAP-188"></a>**[CAP-188: browser views paged](CAP-188.md)** · proposed · A browser view is shown a page at a time. *Implements* [FEA-039: search, sort and filter in browser views](../features/FEA-039.md).
  - **Current**: not met.
- <a id="CAP-189"></a>**[CAP-189: keyword, semantic and hybrid search](CAP-189.md)** · proposed · Browser views are searched by keyword, semantically, and by both together. *Implements* [FEA-039: search, sort and filter in browser views](../features/FEA-039.md).
  - **Current**: not met.

### Tenancy

- <a id="CAP-190"></a>**[CAP-190: local tenancy on DynamoDB, for demos](CAP-190.md)** · proposed · Each instance of an application is entirely private, for demos. *Implements* [FEA-040: tenancy](../features/FEA-040.md).
  - **Current**: not met.
- <a id="CAP-191"></a>**[CAP-191: private tenancy, behind login with sessions](CAP-191.md)** · proposed · An application requires login for any access, and records each session's identity with every transaction. *Implements* [FEA-040: tenancy](../features/FEA-040.md). *Relates to* [CAP-177: sessions and identities from a validated token](CAP-177.md).
  - **Current**: not met.
- <a id="CAP-192"></a>**[CAP-192: sequestered tenancy](CAP-192.md)** · proposed · Many users log in to one application instance without seeing one another's data in any way. *Implements* [FEA-040: tenancy](../features/FEA-040.md).
  - **Current**: not met.
- <a id="CAP-193"></a>**[CAP-193: data views shared read-only](CAP-193.md)** · proposed · Users share data views with one another, read-only. *Implements* [FEA-040: tenancy](../features/FEA-040.md).
  - **Current**: not met.
- <a id="CAP-194"></a>**[CAP-194: groups and topics](CAP-194.md)** · proposed · Tenants are organized in groups and topics. *Implements* [FEA-040: tenancy](../features/FEA-040.md).
  - **Current**: not met.
- <a id="CAP-195"></a>**[CAP-195: projections and forms](CAP-195.md)** · proposed · Tenants see data through projections and forms. *Implements* [FEA-040: tenancy](../features/FEA-040.md).
  - **Current**: not met.

### Agent chat integration

- <a id="CAP-196"></a>**[CAP-196: in-app AI chats over modeled data](CAP-196.md)** · proposed · A user creates, holds and manages in-app chat sessions with an AI agent over the app's modeled data. *Implements* [FEA-041: agent chat integration](../features/FEA-041.md).
  - **Current**: not met.
- <a id="CAP-214"></a>**[CAP-214: index-site AI chats with ChatGPT](CAP-214.md)** · proposed · A user chats in the index site with ChatGPT. *Implements* [FEA-041: agent chat integration](../features/FEA-041.md). *Relates to* [CAP-196: in-app AI chats over modeled data](CAP-196.md).
  - **Current**: not met.
- <a id="CAP-215"></a>**[CAP-215: index-site AI chats with Claude](CAP-215.md)** · proposed · A user chats in the index site with Claude. *Implements* [FEA-041: agent chat integration](../features/FEA-041.md). *Relates to* [CAP-214: index-site AI chats with ChatGPT](CAP-214.md).
  - **Current**: not met.
- <a id="CAP-216"></a>**[CAP-216: index-site AI chats with self-hosted models](CAP-216.md)** · proposed · A user chats in the index site with a model they host themselves. *Implements* [FEA-041: agent chat integration](../features/FEA-041.md). *Relates to* [CAP-214: index-site AI chats with ChatGPT](CAP-214.md).
  - **Current**: not met.
- <a id="CAP-217"></a>**[CAP-217: selectable AI models in chats](CAP-217.md)** · proposed · A user selects the AI model each chat is held with. *Implements* [FEA-041: agent chat integration](../features/FEA-041.md). *Relates to* [CAP-196: in-app AI chats over modeled data](CAP-196.md).
  - **Current**: not met.

### MCP integration

- <a id="CAP-201"></a>**[CAP-201: MCP served through the journal protocol](CAP-201.md)** · proposed · A new repository mbse-mcp serves MCP through the journal protocol and schema introspection. *Implements* [FEA-049: MCP integration](../features/FEA-049.md). *Relates to* [CAP-199: journals as queryable stores (mbse-journals)](CAP-199.md).
  - **Current**: not met.

### Constraint enforcement in place of bespoke workarounds

- <a id="CAP-197"></a>**[CAP-197: shared property handling by constraints](CAP-197.md)** · proposed · Properties shared among objects are handled by constraints, not by bespoke code. *Implements* [FEA-042: constraint enforcement in place of bespoke workarounds](../features/FEA-042.md).
  - **Current**: not met.

### Interoperation with imported datatypes

- <a id="CAP-198"></a>**[CAP-198: NumPy, Safetensors, Pandas and Protobuf datatypes](CAP-198.md)** · proposed · Models interoperate with NumPy's, Safetensors', Pandas DataFrames' and Protobuf's datatypes. *Implements* [FEA-043: interoperation with imported datatypes](../features/FEA-043.md).
  - **Current**: not met.

### Stacks

- <a id="CAP-213"></a>**[CAP-213: responsive layout configured in CSS-in-TS](CAP-213.md)** · proposed · The UI's responsive layout is configured in CSS-in-TS. *Implements* [FEA-046: a React, TypeScript and CSS-in-TS UI stack](../features/FEA-046.md). *Relates to* [QUA-011: fully responsive views](../QUALITIES.md#QUA-011).
  - **Current**: not met.
- <a id="CAP-219"></a>**[CAP-219: the schema-driven UI on React Native](CAP-219.md)** · proposed · The schema-driven UI runs on React Native. *Implements* [FEA-050: a React Native UI stack](../features/FEA-050.md). *Relates to* [CAP-001: no-code index view](CAP-001.md).
  - **Current**: not met.
- <a id="CAP-221"></a>**[CAP-221: the logical-view service in TypeScript](CAP-221.md)** · proposed · The service of logical views runs in TypeScript. *Implements* [FEA-051: a TypeScript service stack](../features/FEA-051.md). *Relates to* [CAP-012: logical view endpoints](CAP-012.md).
  - **Current**: not met.
- <a id="CAP-222"></a>**[CAP-222: the schema-driven UI on iOS native](CAP-222.md)** · proposed · The schema-driven UI runs natively on iOS. *Implements* [FEA-052: an iOS native UI stack](../features/FEA-052.md). *Relates to* [CAP-001: no-code index view](CAP-001.md).
  - **Current**: not met.
- <a id="CAP-223"></a>**[CAP-223: the schema-driven UI on Android native](CAP-223.md)** · proposed · The schema-driven UI runs natively on Android. *Implements* [FEA-053: an Android native UI stack](../features/FEA-053.md). *Relates to* [CAP-001: no-code index view](CAP-001.md).
  - **Current**: not met.
- <a id="CAP-224"></a>**[CAP-224: the schema-driven UI on Angular](CAP-224.md)** · proposed · The schema-driven UI runs on Angular. *Implements* [FEA-054: an Angular UI stack](../features/FEA-054.md). *Relates to* [CAP-001: no-code index view](CAP-001.md).
  - **Current**: not met.
- <a id="CAP-225"></a>**[CAP-225: the schema-driven UI on Vue](CAP-225.md)** · proposed · The schema-driven UI runs on Vue. *Implements* [FEA-055: a Vue UI stack](../features/FEA-055.md). *Relates to* [CAP-001: no-code index view](CAP-001.md).
  - **Current**: not met.

### Diagrams

Each is built in mbse-diagrams; the design is [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md#design)'s.

- <a id="CAP-237"></a>**[CAP-237: logical layout schemas](CAP-237.md)** · proposed · `Framework.Logical` models a diagram's logical
  layout, in Python and TypeScript: points, vectors with their rotations, shapes with their origin, border and
  extent points, and containment and adjacency between shapes. *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: met (checked in mbse-diagrams' main at 8bac082: suites PKG and LOG pass in both languages, at 100% coverage).
- <a id="CAP-238"></a>**[CAP-238: container schemas and grid insertion](CAP-238.md)** · proposed · `Framework.Container` models a
  container's cells, their extents and the children in each, and a grid container places children without adjacency
  specs each in its own cell in a predictable sequence, incrementally, in Python and TypeScript. *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: met (checked in mbse-diagrams' main at 7e021ea: suites PKG, LOG and CNT pass in both languages, at 100% coverage).
- <a id="CAP-239"></a>**[CAP-239: grid adjacency](CAP-239.md)** · proposed · A grid container reorders a child when an adjacency
  spec is added, reverts it to its original insertion position when the spec is removed, quantizes or rejects a
  rotation it cannot represent, and gives children sharing a "from" shape and rotation a nested cell container, in
  Python and TypeScript. *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: met (checked in mbse-diagrams' main at 99c77f2: suites PKG, LOG, CNT and ADJ pass in both languages, at 100% coverage).
- <a id="CAP-240"></a>**[CAP-240: conflicting layout rules ignored and requeued](CAP-240.md)** · proposed · Of two trivially
  incompatible rules, the later is ignored and queued, and a mutation that lifts the conflict reapplies the queued
  rules in order: in Python and TypeScript for container layout, in TypeScript for physical layout. *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: not met.
- <a id="CAP-241"></a>**[CAP-241: physical layout schemas](CAP-241.md)** · proposed · `Framework.Physical` models a physical layout's
  relative and absolute coordinates, annotating a logical layout, in Python and TypeScript. *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: met (checked in mbse-diagrams' main at 34aa685: suite PHY passes in both languages, at 100% coverage).
- <a id="CAP-242"></a>**[CAP-242: incremental physical placement](CAP-242.md)** · proposed · Physical layout, in both languages,
  resolves orientations to absolute directions, places points so that every vector's rotation and length hold, sizes
  each cell, container and the diagram just enough to hold what it contains, with a collapsing margin, and enforces the
  minimum shape size, one mutation at a time. *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: met (checked in mbse-diagrams' main at 329f9cd: suite PLC passes in both languages, its values equal
    across them, at 100% coverage).
- <a id="CAP-264"></a>**CAP-264: containment separate from ownership** · proposed · Every shape is a member of its
  diagram, and owned by it, whether or not it is contained; containment is a relation of its own, between a container's
  grid and a child (CAP-280), apart from both, so that a shape moved into or out of a container keeps its identity,
  its object reference and what it owns: its points, vectors and annotations. A shape with no container is at the
  diagram's top level, and removing a shape's containment entry deletes nothing: it moves the shape there, in Python and TypeScript. *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: met (checked in mbse-diagrams' main at 909c7a1: suites LOG, CNT, PHY and PLC pass in both
    languages, at 100% coverage).
- <a id="CAP-280"></a>**[CAP-280: the grid in the logical layout](CAP-280.md)** · proposed · A container, a shape or the
  diagram, owns at most one grid, through `Logical.Owns` as `grid`, and containment links a child to that grid, so that
  a child is contained only by a grid and a container has only one; the diagram's grid holds every shape no other grid
  holds. A grid's span, axis and cell rotation are its own
  properties, written by mutations; the container layout takes them, rearranges a grid's cells when they change, and
  owns each cell through `HasCells`, keyed by its row and column, in Python and TypeScript. *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: met (checked in mbse-diagrams' main at 909c7a1: suites LOG, CNT, ADJ, CNF, PHY and PLC pass in both
    languages, at 100% coverage).
- <a id="CAP-261"></a>**[CAP-261: layout driven by any journal transaction](CAP-261.md)** · proposed · The layout engine
  follows a journal's transaction it is given, any transaction, by its resolved effect (CAP-269): it sections the effect
  into the model's mutations, anticipates what they remove, applies them, and calls the container layout and placement
  functions they imply, so that a diagram's layout is a function of its journal alone, with no caller that knows the
  transaction's kind, in Python and TypeScript. *Implements*
  [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: met (checked in mbse-diagrams' main at 31088fb: suite DRV and every bench suite, through the driver,
    pass in both languages, at 100% coverage).
- <a id="CAP-243"></a>**CAP-243: a diagram displayed from its mutation stream** · proposed · A UI streams a diagram's
  journal, never a snapshot, through the layout engine (CAP-261) and renders its physical layout, frames, points and
  segments, in a viewport of fixed size that rescales when the diagram crosses one of its edges, in TypeScript.
  *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: not met.
- <a id="CAP-262"></a>**CAP-262: a candidate mutation's layout previewed, never journalled** · proposed · The layout a
  candidate mutation would leave is computed and then undone: the mutation and the container layout's adjustments run
  in a transaction that is aborted, and placement's constraint changes are undone exactly, so that its layout returns
  to the one it had, in Python and TypeScript. *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: not met.
- <a id="CAP-263"></a>**CAP-263: touch-first gestures, each one mutation** · proposed · A drag lifts a shape, selects one
  intent from a finite set by drop zone and dwell, previews it (CAP-262), with siblings shifting and a landing pad, and
  on drop inserts one mutation at the view's journal position; adjacency specs and rotations are edited by CAD
  conventions, as [the interaction proposal](../../proposals/INTERACTION.md) states, in TypeScript. *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: not met.
- <a id="CAP-266"></a>**CAP-266: shapes deleted** · proposed · A mutation deletes a shape and what it owns, its
  points, vectors, segments and adjacency specs, and the specs to it from its siblings, and the container layout and
  placement follow it, in Python and TypeScript. No mutation deletes a shape before it: removing a shape from its
  container moves it to the diagram's top level (CAP-264). *Implements* [FEA-056: fungible diagramming keeps agents and humans in the loop](../features/FEA-056.md).
  - **Current**: not met.

## Not yet planned

Capabilities without an ID are not in plan yet. Each planned feature's are at the end of its detail file in `../features/`:
detail with closures, closure as a list of chips ([FEA-003: no-code logical views](../features/FEA-003.md)); store over DynamoDB ([FEA-006: persistence](../features/FEA-006.md));
object links in markdown, shared property handling by the UI, and properties as financial, scientific and engineering
values ([FEA-007: property kinds](../features/FEA-007.md)).

## Earlier IDs

| Earlier | Now | Earlier | Now | Earlier | Now |
|---|---|---|---|---|---|
| C-001 | [PRI-037: the same conformance corpora](../PRINCIPLES.md#PRI-037) | C-008 | [PRI-039: 100% coverage of both](../PRINCIPLES.md#PRI-039) | C-015 | [CAP-038: every construct of Python's standards](CAP-038.md) |
| C-002 | [CAP-025: nothing mandatory but by constraint](#CAP-025) | C-009 | [PRI-040: deliberate differences listed](../PRINCIPLES.md#PRI-040) | C-016 | [CAP-039: schemas round-trip through Python3](CAP-039.md) |
| C-003 | [CAP-026: Python, TypeScript and C and C++ read as written](CAP-026.md) | C-010 | [CAP-033: undeclared properties preserved](#CAP-033) | C-017 | [FEA-021: every generation ambiguity a parameter](../features/FEA-021.md) |
| C-004 | [CAP-027: Python3 source generated from schemas](CAP-027.md) | C-011 | [CAP-034: schemas specialized by classifier intersection and union](#CAP-034) | C-018 | [CAP-041: every kind of participant](#CAP-041) |
| C-005 | [CAP-028: layered interaction models](#CAP-028) | C-012 | [CAP-035: schema evolution](#CAP-035) | C-019 | [CAP-042: data generated from constraints](CAP-042.md) |
| C-006 | [CAP-029: three-valued constraint checking](CAP-029.md) | C-013 | [CAP-036: complete kinds for Python, TypeScript and C and C++](CAP-036.md) | C-020 | [CAP-043: constraints resolved in any direction](#CAP-043) |
| C-007 | [PRI-038: the same cases in both languages](../PRINCIPLES.md#PRI-038) | C-014 | [CAP-037: Python and TypeScript trees as faithful as the reference front end's](CAP-037.md) | C-021 | [CAP-044: Verilog and SystemVerilog read by slang](CAP-044.md) |

[CAP-001: no-code index view](CAP-001.md) to [CAP-023: relation inspector, read-only](CAP-023.md) kept the IDs they had in the workspace's former `VISUALIZATION.md`.

## Open items


- **Which parser for each language** (low priority). Tolerance and spec-awareness differ by language, as the editors'
  language services show. TypeScript's compiler, which tsserver is, parses any text to a full tree, type errors never
  affecting it. Python's semantic errors never affect a parse; CPython's `ast` fails only on syntax errors, without
  recovery, while Pyright's parser (Pylance's; MIT, written in TypeScript) and Ruff's recover from them. slang parses
  tolerantly and elaborates separately. C++ is the exception: its grammar depends on whether a name is a type, so a
  parser must resolve names, and Clang drops what it cannot resolve; EDG (Microsoft's C/C++ IntelliSense) copes but
  is commercial, so for Ccpp [CAP-068: C and C++ read by Clang](CAP-068.md) conflicts with [CAP-026: Python, TypeScript and C and C++ read as written](CAP-026.md). [CAP-068: C and C++ read by Clang](CAP-068.md) keeps Ccpp's front end among its open questions until this is decided.
- The capabilities above are drafted from each repository's status sections; confirm them, then remove those sections
  and cite the capabilities instead. Schema capabilities land in mbse-schemas first, then in its dependents, each
  pinning the new release.
- **[CAP-033: undeclared properties preserved](#CAP-033) implements no feature.** It implemented F-005, now a quality ([QUA-002: open-world models](../QUALITIES.md#QUA-002)). Preserving undeclared data is not
  refinement ([FEA-020: refinable models](../features/README.md#FEA-020)); a feature for it is missing.
- **[CAP-015: transaction provenance](CAP-015.md) sits under [FEA-007: property kinds](../features/FEA-007.md)** as it was first placed; provenance may be a feature of its
  own.

---

<!-- nav -->
[← Features](../features/README.md) · [Home](../README.md) · [Principles →](../PRINCIPLES.md)
