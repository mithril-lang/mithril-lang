# Representing the DoDAF 2.02 logical model in Mithril

<!-- ontology-document: doc-docs-language-dm2-logical-model -->

**Design proposal, not implemented by the v1 compiler.** The semantic authority
for this profile is the [DoDAF 2.02 logical model](https://dowcio.war.gov/Library/DoD-Architecture-Framework/dodaf20_logical/).
A consumer should be able to recover the named schema relationships from a single
`.mith` file without consulting a generator, a label dictionary or a vendor SDK.

For example, `associationOfInformation` has three ordered positions, all typed
`InformationType`. A binary edge loses the third participant. Equally, three
unordered references to the same class cannot recover the position numbers.
The profile therefore preserves the tuple and its ordered places before any
consumer builds a binary navigation view.

## Sources and scope

Use the [reviewable source extract](https://github.com/mithril-lang/ontology/blob/a0c9f1a67525edaf0e5e29a8ef347f8893ce97f8/source/dm2-2.02.edn)
for the reference fixture. Its source hashes identify the dictionary and the
Enterprise Architect (EA) model separately.

* Dictionary rows marked `a. In Model` establish spelling, definition and whether
  a term is an association. The EA connectors establish generalization, membership
  and place types. Preserve the raw direction of each connector as migration
  evidence, but do not confuse a UML dependency arrow with tuple order. For the
  dependency-stereotyped `powertypeInstance` and `typeInstance` connectors, the
  raw EA start is position 2 and the raw EA end is position 1; materialize the
  DM2 tuple in the reverse order required by positions 1 and 2.
* Preserve named external endpoints and record their origin. An unresolved,
  unnamed endpoint belongs in a diagnostic with its source location. Do not
  invent an IRI or silently count it as supported. The pinned extract records
  three unnamed type-instance connectors and one unnamed place connector.
* This proposal covers ontology schemas. It leaves architecture instance
  serialization, viewpoint membership, IDEAS four-dimensional inference and
  [PES exchange](https://dowcio.war.gov/Library/DoD-Architecture-Framework/dodaf20_pes/)
  as separate contracts. It does not claim DoDAF conformance.

## Document contract

The two new header arguments occur together on `mithril/ontology`.
The following is a fragment, with ordinary profile declarations and referenced
nodes omitted. Use absolute IRIs in the file.

```clojure
(mithril/ontology
  :dm2/version "2.02"
  :dm2/projection "ldm-v1"
  :id "https://mithril.fund/ontology/dm2/2.02"
  :graph
  [(owl/object-property
     :id "https://mithril.fund/ontology/dm2/2.02#associationOfInformation"
     :dm2/origin "dictionary"
     :rdfs/domain "https://mithril.fund/ontology/dm2/2.02#InformationType"
     :rdfs/range "https://mithril.fund/ontology/dm2/2.02#InformationType")
   (dm2/place3-type
     :subject "https://mithril.fund/ontology/dm2/2.02#associationOfInformation"
     :object "https://mithril.fund/ontology/dm2/2.02#InformationType")])
```

The existing RDF, OWL and SHACL profile requirements still apply. A profile
reader resolves all declarations before checking references. Resolution uses
only the document and an explicitly pinned DM2 base supplied by the caller.
No implicit network lookup is permitted. The base file itself is self-contained.

### Terms and facets

Use the full, case-sensitive IRI as identity. Index declarations by (IRI, facet)
so `TupleType`, `tuple` and `WholePartType` can each have both a class and a
property declaration. Never merge their two hierarchies. A term has one origin
across its facets. The closed `:dm2/origin` values are:

| Value | Admission |
|---|---|
| `"dictionary"` | Exact term from the pinned in-model set, including its authorized facets |
| `"ea-external"` | Named endpoint in the pinned external set, excluded from the dictionary count |
| `"specialization"` | New IRI outside the reserved base, with a verified same-facet path to DM2 |

An origin label cannot confer authority. Check the IRI and facet against the
base. Keep the full description even if a consumer chooses a shorter display
label. Never derive origin by matching description text.

### Relations

Represent instance links as schema facts, not subclass edges. All four new
forms take exactly one `:subject` and one `:object`, each an absolute IRI.
The examples abbreviate the reference base with local names for readability.

| Surface in the graph | Predicate | Subject → object | Reference count |
|---|---|---|---:|
| `:rdfs/sub-class-of` | rdfs:subClassOf | Activity → IndividualType | 205 |
| `:rdfs/sub-property-of` | rdfs:subPropertyOf | associationOfInformation → tuple | 103 |
| `:rdfs/domain` | rdfs:domain | activityPerformedByPerformer → Performer | 86 |
| `:rdfs/range` | rdfs:range | activityPerformedByPerformer → Activity | 88 |
| `dm2/powertype-instance` | ideas:powertypeInstance | ActivityType → Activity | 106 |
| `dm2/type-instance` | ideas:typeInstance | SingletonIndividualType → Individual | 6 |
| `dm2/place-type` | ideas:placeType | TupleType → Type, tuple → Thing | 2 |
| `dm2/place3-type` | ideas:place3Type | associationOfInformation → InformationType | 1 |

The local `ideas:` namespace is `https://mithril.fund/ontology/dm2/2.02/ideas#`.
It is not an official DoD namespace. Both membership endpoints may denote
terms with association facets. Validate the ordered pair against the pinned
relations for base terms after applying the reversal contract above. For
`powertypeInstance`, position 1 is the `Powertype` endpoint and position 2 the
`Type` endpoint; for `typeInstance`, position 1 is the `Type` endpoint and
position 2 the `Thing` endpoint. Do not turn membership into RDF type, subclass,
inverse membership or a fact about an individual architecture.

## Type checking and lowering

1. Validate the header, origins, declarations and relation operands. Reject
   conflicting declarations within a facet, duplicate facts and unresolved references. A place
   subject requires a property facet and its type requires a class facet.
2. Build separate acyclic class and property graphs. Check every declared
   parent, including all branches of multiple inheritance. Require every
   specialization to reach a base term of the same facet. Reject a cycle even
   when another path reaches DM2.
3. Keep the general place constraint distinct from numbered positions.
   Positions 1 and 2 come from domain and range. Position 3 comes from
   `place3Type`. General `placeType` constrains all positions of that tuple.
   An unspecified position remains unknown. A renderer may use a documented
   fallback for display, but must never write the fallback back as source data.
4. For specializations, inherit every applicable place constraint. A supplied
   type must equal or transitively specialize **each** applicable class bound.
   Preserve inherited positions and their order. Never reduce a ternary tuple
   to two positions. Where bounds are incomparable, require an explicit common
   subtype before materializing a single target type. Do not infer compatible
   types from labels, powertype membership or grammatical word order.
5. Lower each relation to exactly one IRI-valued default-graph quad using
   the table above. Encode version and projection on the ontology IRI and
   origin on the term IRI as string literals with predicates `version`,
   `projection` and `origin` in the local namespace
   `https://mithril.fund/ontology/dm2/2.02/profile#`. Emit one origin per IRI.
   Keep metadata separate from domain vocabulary. Follow the
   [canonical dataset rules](spec/rdf-owl-shacl-sform.md#22-canonical-dataset-rules).
   Inverse lowering restores both facets and orders positions by number.
6. Include the new facts in identity and validation. Reordering assertions
   must preserve the canonical digest. Changing a place or membership must
   either change it or fail validation. Unsupported consumers must reject the
   profile explicitly rather than drop its additional fields.

## Compatibility and acceptance

Keep legacy files, canonical bytes and CIDs unchanged. Files without both new
keys and without DM2-only syntax retain legacy semantics. A missing header half,
unknown version or a new form in legacy mode must fail closed. Introduce the
new profile in a versioned context and artifact distinct from ontology-v1.
A migrated document receives a new identity and records its predecessor in the
migration receipt. A legacy file alone cannot supply the missing facts. Require
the pinned extract for migration and report every addition and unresolved gap.

For the **reference fixture only**, verify 254 dictionary terms, 39 external
terms, 293 distinct IRIs, 196 class declarations, 100 property declarations
and 83 node shapes. Compare the exact relation sets in the table, not only
counts. A consumer that projects tuples as objects should recover 201
position links, 100 navigation links and 112 membership links. The 413 links
are a regression oracle for that projection, not a universal DM2 requirement.

| Test | Required result |
|---|---|
| Reorder declarations, round-trip through canonical quads | Same term facets, origins, shapes, relation sets and digest |
| Subclass of Performer replaces Performer at place 1 | Accept if every inherited bound holds |
| New term without a DM2 ancestor, cyclic parents or forged base origin | Reject with offending IRI and path |
| Replace Type with Thing on TupleType | Reject widening, including on indirect subproperties |
| Materialize raw EA connector `[Activity, ActivityType]` | Emit `ActivityType → Activity`, never the raw connector order |
| Remove the third place or reverse a membership in the reference | Reject the changed pair even if counts match |
| Remove a membership from a legacy conversion input | Report incomplete coverage, never synthesize it |
| Unresolved endpoint, duplicate pair or conflicting place types | Reject with predicate, subject and source span |

## Implementation status

This is a proposed extension to the closed Form contract in
[form.cljc](../../src/mithril/form.cljc) and
[compiler.cljc](../../src/mithril/compiler.cljc). The token grammar already
admits qualified tags and keywords. The tag and field tables, pinned context,
compiler, inverse projection, reasoning boundary and conformance tests need
separate implementation. The existing vocabulary enforcement work is tracked
under MITHRIL-3009. Neither a successful parse nor a downstream build alone
establishes profile conformance.
