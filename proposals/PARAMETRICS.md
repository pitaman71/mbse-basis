# Parametrics

Initiative: [INI-010: schemas framework](PRIORITIES.md#ini-010--schemas-framework).

A model takes parameters ([FEA-033: model parameters](../docs/features/FEA-033.md)). This proposal states how a
parameter is declared, assigned or bound, referenced, validated, substituted, simplified and generated, from one end to
the other. Its central idea is the parameter reference: a value object that stands in a model's data in place of
anything that has a schema, and that a parameter assignment or a parameter binding in an enclosing scope resolves. mbse-schemas' `References` module is the one seam
through which any reference stands in place of a value, so that a parameter reaches every dialect, kind and property
without any of them opting in. The same seam serves the stacked stores, whose objects not yet loaded are references too
([the stacked stores proposal](STACKED-STORES.md)). The capabilities' detail files keep the decisions already taken
about parameters, and this proposal links them rather than restating them.

## Decided

The user decided these rules:

- **Parameters are universal**: "a parameter reference, as a value object, may appear in any data structure in place
  of anything that has a schema."
- **Validation**: "at validation time that parameter reference must be bound in an enclosing scope/context to the right
  kind of schema, or the reference is invalid." A parameter for a value meets this rule where its scope assigns it a
  value, and a parameter for an object where its scope binds it to an object. The user later chose three results in
  place of invalid for a reference that its context leaves unassigned and unbound: "invalid, partial (and valid), bound
  (and valid)" ([CAP-313: parameter references valid where their parameters are assigned or bound](../docs/capabilities/CAP-313.md#decided)).
- **Simplification**: "at simplification time a reference to an unbound parameter is left in the residual, allowing
  ancestors to potentially simplify that out if possible."
- **Code generation**: "at codegen time, parameters should be encoded in constructs idiomatic to the language (such as
  C++ `template`s, C `define`, SV `parameter` or `define`, Python generics, etc.)"
- **Capabilities quantify the feature**: "At the feature level support for parameter references anywhere is a work in
  progress quantified by capabilities that once fully fulfilled make it universal."
- **Simpler, not more complicated**: "I would also like us to exploit this ground-level design to make implementation
  much simpler rather than more complicated."
- **`References` as the point of entry**: "can we use References.py/ts as a designated point of entry to avoid a broader
  overhaul? Perhaps we can minimize ripple effects to other repositories by ensuring references are first-class citizens
  of the framework."
- **The wire format**: "I believe we already have a durable principle in place that makes "never guess the schema"
  concrete in this and all cases". A reference is written by the wire rule of
  [PRI-025: never guess the schema](../docs/PRINCIPLES.md#PRI-025), which the user stated: it carries a reference to its schema
  wherever the schema that the parser expects at its node leaves it ambiguous. It is written through the visitor
  protocol, as [PRI-026: serialization through the visitor protocol](../docs/PRINCIPLES.md#PRI-026) requires.
- **Stacked stores in parallel**: "We should plan the work to stabilize references so that the stacked stores work can
  resume in parallel asap."
- **Values are assigned, objects bound**: "Values are not bound. Values are assigned." A parameter is assigned a value,
  through a parameter assignment ([VOC-040: parameter assignment](../docs/VOCABULARY.md#VOC-040)), and bound to an
  object, through a parameter binding ([VOC-038: parameter binding](../docs/VOCABULARY.md#VOC-038)).
- **A model holds its parameter assignments in a context**: "(a) is the correct version", of the options that
  [CAP-163: parameters assigned, bound, applied and generated beyond mbse-schemas](../docs/capabilities/CAP-163.md#decided)'s design offered. mbse-schemas removes
  `Parametrics.AssignsValue`, `Parametrics.BindsObject` and `Parametrics.extend`, with the commit check that refuses a
  parameter assignment or a parameter binding of a parameter that the object's schema does not declare. A model that
  assigns values to parameters or binds them holds its parameter assignments and parameter bindings in an ordinary
  property of its own schema, whose schema is `Contexts.OfContext`, and the model declares that property in its own
  install. No validation resolves a parameter reference through the removed entries (mbse-schemas' PAR-12), so that
  their removal takes away nothing that works today; the only checks that read them check the entries themselves, and go
  with them. `Provenance.extend` is a helper of the same kind, which gives a schema the adjacencies through which its
  objects hold their records; this decision does not cover it, and whether it stays is undecided.
- **Parameter bindings and symbol bindings**: "Parameter binding and symbol binding have different meanings and should
  be used as phrases, not just "binding"." A frame holds a symbol binding for each of its symbols, to an object or to a
  parameter, and it assigns values to variables; frames stay in mbse-schemas. An expression root that declares
  parameters may also hold parameter assignments and parameter bindings for one or more of them; those go in
  mbse-expressions.
- **A schema declares, its data assigns and binds**: "Schemas may hold parameter declarations. Parameter bindings should
  be held by the data object governed by that schema." The data object holds its parameter assignments too.
- **Dialects define what assigns or binds a parameter**: "I don't know that we need a generic
  `Parametrics.AssignsValue` and `Parametrics.BindsObject` separate from a term object. Rather perhaps this is a schema
  pattern that dialects should define and which procedures (validation, simplification, comparison, etc.) should
  interpret." A dialect's own term object holds the parameter assignments and parameter bindings, through its own
  schema ([CAP-313: parameter references valid where their parameters are assigned or bound](../docs/capabilities/CAP-313.md#decided)).
- **A parameter is a named reference**: the user chose that a parameter, in an expression, is written as a name, and
  that simplification takes a parameter's value from the scope first, and from the parameter assignments stored in a
  model later. A parameter reference holds its parameter's name and nothing else.

The capabilities' detail files hold the user's earlier decisions about parameters, which this proposal builds on:
[CAP-112: parameters modeled as schema data](../docs/capabilities/CAP-112.md#decided) (a parameter is for a value or for
an object, exactly one; parameters are names only; parameters that denote domains belong to mbse-expressions),
[CAP-113: parameters bound at their definitions](../docs/capabilities/CAP-113.md#decided) (`AssignsValue`'s `value`
is an entry property and `BindsObject`'s object a third link), and
[CAP-114: parameter bindings are substituted and checked](../docs/capabilities/CAP-114.md#decided) (a type parameter's
constraint starts at level 0, with level 2 planned).

## A parameter's life

### Declared

A definition, a schema of any kind, declares its parameters, as mbse-schemas' `Parametrics` module builds them
([CAP-112: parameters modeled as schema data](../docs/capabilities/CAP-112.md), met). A parameter is a
`Schemas.OfParameter`, with a name. It is for a value of one schema (`Parametrics.ForValue`) or for an object of one
object schema (`Parametrics.ForObject`), exactly one. A definition holds its parameters through
`Parametrics.HasParameters`, as one `Parametrics.OfParameters`.

### Assigned and bound

A parameter is assigned a value, and bound to an object. Parameter assignments and parameter bindings exist in two
repositories, and symbol bindings in one ([VOC-040: parameter assignment](../docs/VOCABULARY.md#VOC-040),
[VOC-038: parameter binding](../docs/VOCABULARY.md#VOC-038), [VOC-037: symbol binding](../docs/VOCABULARY.md#VOC-037)).
In mbse-schemas, a data object may hold parameter assignments and parameter bindings for the parameters that its schema
declares, and a frame holds a symbol binding for each of its symbols, to an object or to a parameter, and assigns values
to its variables. In mbse-expressions, an expression root that declares parameters may hold parameter assignments and
parameter bindings for one or more of them, and an application holds them for the parameters of the definition it
applies, by name, and partially where it gives some parameters alone. A parameter given no argument stays unassigned
and unbound. A dialect defines the statements that assign or bind
parameters, as it defines its other terms, and its procedures interpret them: validation, simplification and comparison
each take a parameter context, and make a sub-context where they meet such a statement
([CAP-313: parameter references valid where their parameters are assigned or bound](../docs/capabilities/CAP-313.md)). In mbse-expressions' simplification, the scope that the
caller gives is such a context.

### Referenced

A parameter reference, `References.OfParameter`, designates a parameter by its name, and holds nothing else. It is a value object, beside
mbse-schemas' other references: `References.OfObject`, `OfEntry`, `OfProperties` and `OfFrame`. One rule makes it
universal. Wherever a value of a schema S is expected, a reference may stand in its place, valid where it resolves to
something of S, and invalid where it resolves to something else. The rule is one predicate, which every place that
checks a value against its schema calls. In mbse-schemas those places are, in each language: the proxies' check that a
written value is of its declared schema, together with the write paths of scalars and containers; the proxies' check
of what a link accepts, where a reference already stands in for an object; validation of a value; validation of an
entry; and the plain form's encoder and decoder.

### Validated

A parameter reference is valid where an enclosing definition or application declares its parameter, and assigns it a
value, or binds it to an object, of the schema that the reference stands for. Validation reports as invalid a parameter
reference whose parameter is neither assigned nor bound, and one whose parameter is assigned a value, or bound to an
object, of another schema. A parameter assignment's value is checked against its parameter's `ForValue` schema, and a
parameter binding's object against its parameter's `ForObject` schema. Data whose schema depends on a parameter that its
scope leaves unassigned and unbound is neither valid nor invalid there: validation reports it as unknown.

### Substituted

Every procedure that traverses a dialect's expression or statement tree keeps a context by the dialect's scoping
rules, making a sub-context where it passes through a statement, a term or term clause, that assigns or binds
parameters ([CAP-313: parameter references valid where their parameters are assigned or bound](../docs/capabilities/CAP-313.md)). Substituting is what such a traversal does where its context gives a
parameter a value or an object; it writes new data and changes none, as simplification does. An expression parameter
is a parameter reference in an expression's term, and substituting it is the same operation.

### Simplified

In mbse-expressions, a parameter reference is a leaf of an expression. The simplifier substitutes the value of an
assigned parameter, and it leaves an unassigned one in the residual, where an ancestor may still fold it away (`false && p`). A
type parameter is a parameter reference where a type is expected, and the simplifier substitutes it as it substitutes
any parameter ([CAP-296: simplification over literals, variables and parameters](../docs/capabilities/README.md#CAP-296),
[CAP-298: simplification over type parameters](../docs/capabilities/README.md#CAP-298)).

### Generated

A code generator writes a parameter as the target language's own construct: a C++ template parameter, a C macro, a
SystemVerilog `parameter`, or a Python generic. A parameter stays a parameter in generated code, and is not replaced by
a value before generating ([CAP-345: a code generator writes each parameter as the target language's own construct](../docs/capabilities/CAP-345.md)).

## References as first-class values

### Identity

An object reference's identity is its written form, in one canonical form, so that two references written alike give
one identity whatever the order of their keys. A link's key, and so the key of every relation entry, is built from that
identity.

### Resolution

A parameter reference resolves through a parameter assignment or a parameter binding in its scope. An object reference resolves within a
transaction, as every read does: a symbol given the reference binds what it designates
([CAP-315: every read within a transaction or through a follow](../docs/capabilities/CAP-315.md)). Each layer of a stack
resolves it with its own transaction interpreter, through hooks the layer provides, and no function resolves a reference
over the Store interface from outside a layer ([the stacked stores proposal](STACKED-STORES.md#decided)). A layer that
does not hold the object forwards the transaction down the stack whole, so that resolution never fetches one object at a
time; frames come back up the stack as `References.OfFrame`, each object by its reference. mbse-schemas' private
placeholder for an object of the store below, `Proxies._Unresolved`, therefore becomes a `References.OfObject`
([CAP-308: stacking by mutation transactions, in one round trip](../docs/capabilities/README.md#CAP-308)). A reference
that a transaction does not resolve has the schema that it implies, which the interpreter's hooks give through the
layer's schemas alone, and the caller decides what an unresolved reference means: validation reports it, and
simplification leaves it in the residual.

### The wire form

A reference is written in the plain form as any value object is. Where the schema that the reader expects at a node
already says that the node holds a reference, the reference is written bare. Where the reader could take the node for a
value of the expected schema, the reference carries a reference to its schema, as the user's wire rule requires. The
plain form uses one written form for references, in place of the forms it replaced (`{"ref": ...}` in documents' specs
and `$ref` in the nested expression form); a link's property is `reference`. The written form keeps a reference to a
schema object, which is reached from the singleton `"."`, apart from a reference to data, because the two resolve
differently: a reference to a schema object through the store's schemas, and a reference to data through its objects.
Changing the written form changes the conformance corpora of mbse-schemas, mbse-rest, mbse-expressions and
mbse-programs, the only data written in the forms it replaced, which are regenerated
([CAP-316: one written form for references](../docs/capabilities/CAP-316.md)).

## Capabilities

Each capability is one increment of [FEA-033: model parameters](../docs/features/FEA-033.md) or of
[FEA-028: one Store interface, lazy by default](../docs/features/FEA-028.md), in the order of work:

1. [CAP-311: references stabilized](../docs/capabilities/README.md#CAP-311), in mbse-schemas: `References.OfParameter`
   and an object reference's canonical identity. It landed first, so that the stacked stores' work continues on a
   stable `References`.
2. [CAP-316: one written form for references](../docs/capabilities/README.md#CAP-316), in mbse-schemas: the plain form
   writes every reference in one form. It changes no behavior that a caller sees but the written form of a reference.
3. [CAP-312: a parameter reference in place of anything with a schema](../docs/capabilities/README.md#CAP-312), in mbse-schemas: the one rule,
   in each place that checks a value against its schema, in both languages.
4. [CAP-313: parameter references valid where their parameters are assigned or bound](../docs/capabilities/README.md#CAP-313), in mbse-schemas:
   validation takes a parameter context and reports parameter references invalid, partial or bound. It supersedes
   [CAP-181: parameters wherever literals may appear](../docs/capabilities/CAP-181.md), which asked for the same of
   literals alone, and [CAP-314: parameters assigned or bound by the data objects their schema governs](../docs/capabilities/README.md#CAP-314), whose generic
   relations a dialect's own statements replace.
5. The removal of `Parametrics.AssignsValue`, `Parametrics.BindsObject` and `Parametrics.extend` from mbse-schemas, a
   change to the Parametrics API, as the user decided (Decided, "A model holds its parameter assignments in a
   context"). The mbse-programs port, which it waited for, is released, and it is the first stage of
   [CAP-343: an expression's terms assign values to parameters, bind them to objects and apply definitions](../docs/capabilities/CAP-343.md#design).
6. [CAP-114: parameter bindings are substituted and checked](../docs/capabilities/CAP-114.md), superseded by CAP-313: substituting is what a traversal keeping a
   context does, and checking is validation.
7. [CAP-296: simplification over literals, variables and parameters](../docs/capabilities/README.md#CAP-296) and
   [CAP-298: simplification over type parameters](../docs/capabilities/README.md#CAP-298), in mbse-expressions: the
   simplifier's rule for a parameter reference, and the scope's parameter assignments. These two need only CAP-311 and
   CAP-312, because the caller's scope assigns the parameters, so they may proceed beside steps 4 to 6.
8. [CAP-163: parameters assigned, bound, applied and generated beyond mbse-schemas](../docs/capabilities/CAP-163.md), superseded by three capabilities, each with its own design:
   [CAP-343: an expression's terms assign values to parameters, bind them to objects and apply definitions](../docs/capabilities/CAP-343.md) in mbse-expressions, whose first stage is step 5,
   [CAP-344: a program's statements and definitions assign values to parameters, bind them to objects and refer to them](../docs/capabilities/CAP-344.md) in mbse-programs, and
   [CAP-345: a code generator writes each parameter as the target language's own construct](../docs/capabilities/CAP-345.md) in the code generators.

## Open questions

- **Shapes bound to parameters.** How is a parameter bound into a constraint on the shape of a relation's key, to give a
  tensor's shape ([CAP-313: parameter references valid where their parameters are assigned or bound](../docs/capabilities/CAP-313.md#open-questions))?
- **Equal applications.** Are two applications that substitute alike, such as `Matrix(n, n)` and `Square(n)`, equal
  ([CAP-343: an expression's terms assign values to parameters, bind them to objects and apply definitions](../docs/capabilities/CAP-343.md#open-questions))?
