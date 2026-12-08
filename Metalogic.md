As of v1.0.1

This section presents the mechanized Lean 4 formalization (`lean/`, pinned at `leanprover/lean4:v4.36.0`) for a facts-only declaration-line fragment of Typify v1, together with the page-to-proof verification gate (`scripts/metalogic-check.py`).

## Registered laws

1. [Formality](Metalogic-Formality) — equivalence of the declarative line-denotation judgment and the executable recognizer, uniqueness of emitted fact terms, and decidable line acceptance.
2. [Conservative language extension](Metalogic-Extension) — preservation of every accepted program's ordered fact terms under a fresh, verb-disjoint Typify declaration extension, together with a strict extension witness.
3. [Ontology representation](Metalogic-Ontology) — declaration well-formedness, exact round-trip decoding, program exactness, second-order satisfaction preservation and reflection, and directed relation asymmetry for every well-formed finite vocabulary of individual names, unary class symbols, and binary relation symbols, with the v1.0.0 concrete dialect derived as the witness instance.

## Modeled fragment and lexical boundary

The Lean model operates directly on raw source lines (`SourceLine := String`) and ordered lists of raw source lines (`SourceProgram := List SourceLine`), rather than pre-tokenized syntax trees:

- **Characters and line classification** (`src/syntax.rkt:blank?`, `trim`, `classify`; see [Language](Language#lines)): a legal fragment line uses printable ASCII code points (`0x20..0x7E`) and horizontal tabs (`0x09`), with no carriage returns (`\r`), embedded newlines (`\n`), or other control characters (`isLegalChar`). Leading and trailing spaces and tabs are stripped (`trimChars`). Blank lines and `#`-prefixed lines (`isBlankOrCommentLine`) emit no term; reserved `?`-prefixed question lines (`isQuestionChars`; see [Questions](Questions)) are outside the modeled facts-only fragment; every other legal line is a content line (`FragmentLine`) and is split at its first `:` into a trimmed non-empty verb and a trimmed right-hand side (`splitColonLine` and `HasColonShape`).
- **Object-language declarations as Typify declaration data** (`Decl` and `DeclData := List MetaLine`, corresponding to `declare-class`, `declare-constructor`, `declare-form`, and `declare-meaning` in `src/meta.rkt`, and the checks in `src/language.rkt` and `src/classes.rkt`; see [Classes](Classes) and [Terms and counts](Terms-and-counts)):
  - `is : <name> = "<lit_1>" | ... | "<lit_k>"` (`MetaLine.isClass`): unreserved identifier `<name>` (`isNameToken`, excluding reserved meta, built-in class, and library names) over a non-empty duplicate-free finite list of outer-trimmed non-comment printable ASCII tokens free of horizontal tabs, `"`, and `\` (`isLegalToken`);
  - `term : <ctor> : <c_1>` and `term : <ctor> : <c_1> <c_2>` (`MetaLine.termUnary`, `MetaLine.termBinary`): first-order fact constructors of arity 1 or 2 over declared classes (note: `reservedNames` in `FormalityStatement.lean` does not exclude `if`, `each`, or `context`, whereas `src/language.rkt` refuses `term` and `primitive` constructors with those three names with `E_DECLARATION`);
  - `form : <verb> : <<slot>>` with `does : <ctor> <<slot>>` (unary) and `form : <verb> : <<slot_1>><sep><<slot_2>>` with `does : <ctor> <<d_1>> <<d_2>>` (binary): distinct verb-headed forms (`noDupKeys FormDecl.verb`, preventing `E_FORM_SHADOW`), distinct placeholder names (`slot_1 != slot_2`) naming declared classes, capture-only `does` matching the declared constructor parameter classes (`E_TERM_CLASS`), printable ASCII non-empty separator `<sep>` free of horizontal tabs, `<`, and `>` (`isLegalSeparator`), and the syntactic delimiter-unambiguity condition `noEarlySepMatch` requiring that for every literal `u` of `<slot_1>`'s class, `<sep>` does not match inside `u ++ sep` prior to `|u|` (`E_CLASS_OVERLAP` in `src/classes.rkt:class-delimiter-witness`).
- **Observation scope**: declaration well-formedness (`compileMeta` / `WellFormedDecl`), line and program acceptance (`recognizeLine`, `readProgram`), and the exact ordered list of emitted `FactTerm` records. Concrete declarations (`witnessBaseDecl` and `witnessExtDecl` / `ontologyDecl`) are included directly in the statements so no universal claim is vacuous.

## Sorts, quantifier domains, and symbol key

Every law page displays a single complete many-sorted second-order formula mechanically reflected from the kernel `Expr` of its designated Lean `Prop` definition.

### Sorts and quantifier domains

| Displayed sort | Qualified Lean type | Quantifier domain |
| --- | --- | --- |
| $\mathsf{Decl}$ | `TypifyMetalogic.Decl` | Compiled object-language declarations (`classes`, `terms`, `forms`) |
| $\mathsf{DeclData}$ | `TypifyMetalogic.DeclData` | Finite sequences of Typify meta-language clauses (`List MetaLine`) |
| $\mathsf{Line}$ | `TypifyMetalogic.SourceLine` | Raw source lines (`String`) |
| $\mathsf{Prog}$ | `TypifyMetalogic.SourceProgram` | Ordered lists of raw source lines (`List SourceLine`) |
| $\mathsf{Term}$ | `TypifyMetalogic.FactTerm` | Ground first-order emitted fact terms (`ctor` and `args`) |
| $\mathsf{TermList}$ | `TypifyMetalogic.TermList` | Ordered lists of emitted fact terms (`List FactTerm`) |
| $\mathsf{Vocab}$ | `TypifyMetalogic.Vocabulary` | Finite ontology vocabularies (`subjectClass`, `objectClass`, `names`, `classes`, `relations`) |
| $\mathsf{VocabAssert}$ | `TypifyMetalogic.VocabAssertion` | Ground unary class assertions and directed binary relation assertions over a vocabulary |
| $\mathsf{List}(\mathsf{VocabAssert})$ | `List TypifyMetalogic.VocabAssertion` | Ordered lists of ground vocabulary assertions |
| $\mathsf{String}$ | `String` | Plain individual names and predicate symbol identifiers |
| $\mathsf{Type}$ | `Type` (`Sort 1`) | Arbitrary carrier types $D$ (restricted to nonempty domains by $\mathsf{Nonempty}(D)$) |
| $\mathsf{String} \to D$ | `String -> D` | Interpretations $\mathsf{val}$ assigning an element of $D$ to each name |
| $\mathsf{String} \to D \to \mathsf{Prop}$ | `String -> D -> Prop` | Second-order unary predicates $P(p, d)$ indexed by class symbol $p$ over carrier domain $D$ |
| $\mathsf{String} \to D \to D \to \mathsf{Prop}$ | `String -> D -> D -> Prop` | Second-order directed binary relations $R(r, d_1, d_2)$ indexed by relation symbol $r$ over $D$ |

### Catalogue of definitions, assumptions, and proved laws

No project-specific `axiom` or `opaque` declarations exist anywhere in `lean/`. Every proved law depends exclusively on Lean's standard foundational axioms (`propext`, `Classical.choice`, `Quot.sound`).

| Symbol / Entry | Kind | Qualified Lean declaration & argument order | Meaning |
| --- | --- | --- | --- |
| $\mathsf{d}_{\mathsf{base}}$ | Primitive definition | `TypifyMetalogic.witnessBaseDecl` (0-ary) | Concrete base declaration (`person`, `peer`, unary `member`) |
| $\mathsf{d}_{\mathsf{ext}}$ | Primitive definition | `TypifyMetalogic.witnessExtDecl` (0-ary) | Concrete extended declaration (`person`, `peer`, unary `member`, binary `knows`) |
| $\mathsf{v}_{\mathsf{wit}}$ | Primitive definition | `TypifyMetalogic.witnessVocabulary` (0-ary) | Witness vocabulary generating $\mathsf{d}_{\mathsf{ext}}$ (`["ada", "ben"]`, `["member"]`, `["knows"]`) |
| $\mathsf{t}_{\mathsf{knows}}$ | Primitive definition | `TypifyMetalogic.witnessKnowsTerm` (0-ary) | Ground fact term `["knows", "ada", "ben"]` |
| $\mathsf{WFDecl}(d)$ | Primitive definition | `TypifyMetalogic.WellFormedDecl d` | Checkable syntactic well-formedness of declaration $d$ |
| $\mathsf{WFVocab}(v)$ | Primitive definition | `TypifyMetalogic.WellFormedVocabulary v` | Checkable well-formedness of finite vocabulary $v$ (distinct argument class names, non-empty duplicate-free plain names, duplicate-free unreserved predicate symbols) |
| $\mathsf{vocabDecl}(v)$ | Primitive definition | `TypifyMetalogic.vocabularyDecl v` | Object-language declaration generated from vocabulary $v$ |
| $\mathsf{names}(v), \mathsf{rels}(v)$ | Projections | `TypifyMetalogic.Vocabulary.names v`, `TypifyMetalogic.Vocabulary.relations v` | Individual name list and binary relation symbol list of vocabulary $v$ |
| $\mathsf{FragLine}(\ell)$ | Primitive definition | `TypifyMetalogic.FragmentLine l` | Legal non-blank, non-comment raw source line $\ell$ |
| $\mathsf{recognize}(d, \ell)$ | Primitive definition | `TypifyMetalogic.recognizeLine d l` | Deterministic executable line recognizer returning `Option FactTerm` |
| $\mathsf{Derives}(d, \ell, t)$ | Primitive definition | `TypifyMetalogic.DerivesLine d l t` | Inductive line-denotation judgment built from colon shape, form capture, class membership, and constructor typing |
| $\mathsf{Accepts}(d, \ell)$ | Primitive definition | `TypifyMetalogic.AcceptsLine d l` | Executable boolean line-acceptance predicate |
| $\mathsf{compileMeta}(m)$ | Primitive definition | `TypifyMetalogic.compileMeta m` | Compiles Typify meta-language clause list $m$ to `Option Decl` |
| $\mathsf{extend}(m_1, m_2)$ | Primitive definition | `TypifyMetalogic.appendDeclData m1 m2` | Concatenates base declaration clauses $m_1$ and extension clauses $m_2$ |
| $\mathsf{FreshExt}(m_1, m_2)$ | Primitive definition | `TypifyMetalogic.FreshExtension m1 m2` | Checkable freshness of extension classes, constructors, and form verbs |
| $\mathsf{readProg}(d, p)$ | Primitive definition | `TypifyMetalogic.readProgram d p` | Evaluates program $p$ under $d$ to `Option TermList` |
| $\mathsf{unaryAssert}(p, x)$ | Constructor | `TypifyMetalogic.VocabAssertion.unary p x` | Ground unary class assertion $p(x)$ |
| $\mathsf{binAssert}(r, x, y)$ | Constructor | `TypifyMetalogic.VocabAssertion.binary r x y` | Ground directed binary relation assertion $r(x, y)$ |
| $\mathsf{AdmissibleIn}(v, A)$ | Primitive definition | `TypifyMetalogic.AdmissibleIn v A` | Every predicate symbol and individual name in assertion list $A$ belongs to vocabulary $v$ |
| $\mathsf{encodeVocab}(A)$ | Primitive definition | `TypifyMetalogic.encodeVocabAssertions A` | Encodes assertion list $A$ as Typify program lines (`p : x`, `r : x = y`) |
| $\mathsf{decodeVocab}(v, T)$ | Primitive definition | `TypifyMetalogic.decodeVocabTerms v T` | Partial inverse decoding emitted fact terms $T$ under $v$ back to `Option (List VocabAssertion)` |
| $\mathsf{SatVocabSrc}(D, \mathsf{val}, P, R, A)$ | Primitive definition | `TypifyMetalogic.SatisfiesVocabSource D val P R A` | Independent model-theoretic satisfaction of vocabulary assertions $A$ in $(D, \mathsf{val}, P, R)$ |
| $\mathsf{SatVocabOut}(v, D, \mathsf{val}, P, R, O)$ | Primitive definition | `TypifyMetalogic.SatisfiesVocabOutput v D val P R O` | Independent model-theoretic satisfaction of reader output $O$ under vocabulary $v$ in $(D, \mathsf{val}, P, R)$ |
| External assumptions | Assumption inventory | *(none)* | Zero unchecked `axiom` or `opaque` declarations |
| `formality_law` | Proved law | `TypifyMetalogic.formality_law : TypifyMetalogic.FormalityLaw` | Inhabits `FormalityLaw` |
| `extension_law` | Proved law | `TypifyMetalogic.extension_law : TypifyMetalogic.ExtensionLaw` | Inhabits `ExtensionLaw` |
| `ontology_vocabulary_law` | Proved law | `TypifyMetalogic.ontology_vocabulary_law : TypifyMetalogic.OntologyVocabularyLaw` | Inhabits `OntologyVocabularyLaw` (and derives `TypifyMetalogic.ontology_law : TypifyMetalogic.OntologyLaw` via $\mathsf{vocabDecl}(\mathsf{v}_{\mathsf{wit}}) = \mathsf{d}_{\mathsf{ext}}$) |

## Meaning of the hypotheses

- $\mathsf{WFDecl}(d)$ requires duplicate-free class, constructor, and form-verb tables, non-empty legal literal sets, declared parameter classes, distinct binary placeholder names, and `noEarlySepMatch` separator non-overlap (`E_CLASS_OVERLAP` and `E_FORM_SHADOW` fail closed when violated).
- $\mathsf{FragLine}(\ell)$ restricts single-line `Formality` claims to legal facts-only content lines (blank and `#`-comment lines are handled at the program level by $\mathsf{readProg}$, and `?`-prefixed question lines are outside the modeled fragment).
- $\mathsf{compileMeta}(\mathit{base}) = \mathsf{some}(d_{\mathsf{base}})$, $\mathsf{compileMeta}(\mathsf{extend}(\mathit{base}, \mathit{ext})) = \mathsf{some}(d_{\mathsf{ext}})$, and $\mathsf{FreshExt}(\mathit{base}, \mathit{ext})$ require both the base declaration data and the extended declaration data to compile cleanly while keeping old classes, constructors, and form verbs disjoint from the extension's additions, with no new program-level count obligations.
- $\mathsf{WFVocab}(v)$, $\mathsf{Nonempty}(D)$, and $\mathsf{AdmissibleIn}(v, A)$ restrict ontology satisfaction equivalence to well-formed finite vocabularies (whose plain individual names exclude spaces and `'='`, preventing separator overlap with `" = "`), nonempty interpretation domains, and assertion lists over $v$'s declared names and predicate symbols (out-of-vocabulary names such as `mentors : ada = dan` are rejected with `E_CLASS`).

## How to reproduce the check

With Racket 9.3 CS and Lean `v4.36.0` on `PATH` (if Lean is managed by `elan` with no default toolchain configured, `scripts/metalogic-check.py` invokes `lean --version` in the current directory (the repository root in the commands below), which has no `lean-toolchain` file; put the `v4.36.0` toolchain's `bin/` directory ahead of `elan`'s proxy on `PATH`, or pass `--lean-bin /path/to/v4.36.0/bin`):

```sh
cd lean && lake build
cd ..
python3 -B scripts/metalogic-check.py --mode ci --repo-dir .
```

To verify the full page-to-proof correspondence and link inventory against a checkout of this wiki (default branch `master`; cloned as `../typify.wiki` by `git clone https://github.com/CMZN-Consulting/typify.wiki.git`) for the tagged `typify` commit `v1.0.1` (whose commit SHA the law pages' `Statement` and `Proof` links pin), pass `--source-ref v1.0.1` (or check out tag `v1.0.1`):

```sh
python3 -B scripts/metalogic-check.py --mode full --source-ref v1.0.1 --repo-dir . --wiki-dir ../typify.wiki
```

On a checkout of `main` ahead of `v1.0.1` where `lean/`, `src/`, and `test/metalogic-conformance.json` still match `v1.0.1` (`--mode rehearsal` exists on `main`, not at tag `v1.0.1`), run:

```sh
python3 -B scripts/metalogic-check.py --mode rehearsal --repo-dir . --wiki-dir ../typify.wiki
```

In CI, the job `Lean / zero sorry` runs `scripts/metalogic-check.py --mode ci` on pull requests and on `main`. On the packaged release candidate, before tag attestation, the release-blocking job `Lean / zero sorry` runs `--mode full` against a checkout of this wiki, so a release fails when a law page's formula or links differ from its tagged source.

## What a green result establishes

A passing run establishes:

1. **Inventory bijection**: the three frozen v1 law identifiers match the four `Metalogic` wiki pages (`N + 1`) and the six tracked `.lean` files (`2N`), with no orphan files, reused paths, or unindexed section pages.
2. **Kernel-checked proofs without placeholders**: every tracked `.lean` file compiles under `leanprover/lean4:v4.36.0` with zero comments, zero `sorry`/`admit` tokens (including unused helpers), zero user axioms, and no transitive kernel dependencies outside `propext`, `Classical.choice`, and `Quot.sound`; each proof module directly imports its paired statement module and proves that exact named `Prop`.
3. **Mechanical formula correspondence**: each law page's `$$ ... $$` display-math formula equals the canonical TeX mechanically reflected from the elaborated Lean `Prop` over the symbol table above, and its `Statement` and `Proof` links resolve to the exact verified source commit.
4. **Finite cross-reader conformance**: all positive and negative declaration and program fixtures in `test/metalogic-conformance.json` produce identical verdicts and ordered fact terms in both the Lean executable model and the Typify reader.

Passing does **not** establish a formal verification of the Racket reader implementation beyond the finite conformance suite (in particular, the Lean model admits `if`, `each`, and `context` as constructor names while the Racket reader refuses them with `E_DECLARATION`, a gap not exercised by the finite suite), ontology entailment or OWL compatibility, unrestricted reflection outside the admissible ground vocabulary, or tautologicity under arbitrary reinterpretations of the Typify-specific definitions.
