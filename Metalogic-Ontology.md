As of v1.0.0

See [Metalogic](Metalogic) for the modeled fragment, sort domains, and symbol key.

Encoding any finite list of admissible ground unary class assertions and directed binary relation assertions into the ontology dialect and reading the resulting Typify program recovers the exact input assertions upon decoding, preserves and reflects truth under every interpretation over any nonempty domain, and distinguishes opposite directions of an asymmetric relation.

$$
\mathsf{WFDecl}(\mathsf{d}_{\mathsf{ont}}) \land \left(\forall assertions : \mathsf{AssertList},\; \mathsf{Admissible}(assertions) \implies \left(\exists terms : \mathsf{TermList},\; \mathsf{readProg}(\mathsf{d}_{\mathsf{ont}}, \mathsf{encode}(assertions)) = \mathsf{some}(terms) \land \mathsf{decode}(terms) = \mathsf{some}(assertions)\right)\right) \land \left(\forall D : \mathsf{Type},\; \mathsf{Nonempty}(D) \implies \left(\forall \mathsf{val} : \mathsf{Name} \to D,\; \forall P : D \to \mathsf{Prop},\; \forall R : D \to D \to \mathsf{Prop},\; \forall assertions : \mathsf{AssertList},\; \mathsf{Admissible}(assertions) \implies \mathsf{SatSrc}(D, \mathsf{val}, P, R, assertions) \iff \mathsf{SatOut}(D, \mathsf{val}, P, R, \mathsf{readProg}(\mathsf{d}_{\mathsf{ont}}, \mathsf{encode}(assertions)))\right)\right) \land \left(\exists D : \mathsf{Type},\; \mathsf{Nonempty}(D) \land \left(\exists \mathsf{val} : \mathsf{Name} \to D,\; \exists P : D \to \mathsf{Prop},\; \exists R : D \to D \to \mathsf{Prop},\; R(\mathsf{val}(\mathsf{ada}), \mathsf{val}(\mathsf{ben})) \land \lnot R(\mathsf{val}(\mathsf{ben}), \mathsf{val}(\mathsf{ada})) \land \mathsf{SatOut}(D, \mathsf{val}, P, R, \mathsf{readProg}(\mathsf{d}_{\mathsf{ont}}, \mathsf{encode}(\mathsf{singleRel}(\mathsf{ada}, \mathsf{ben})))) \land \lnot \mathsf{SatOut}(D, \mathsf{val}, P, R, \mathsf{readProg}(\mathsf{d}_{\mathsf{ont}}, \mathsf{encode}(\mathsf{singleRel}(\mathsf{ben}, \mathsf{ada}))))\right)\right)
$$

**Boundary example.** Over the admissible individual vocabulary `{"ada", "ben"}`, `knows : ada = ben` emits `["knows", "ada", "ben"]` while `knows : ben = ada` emits `["knows", "ben", "ada"]`, which have opposite truth values in the two-element asymmetric interpretation where $R(\mathsf{val}(\mathsf{ada}), \mathsf{val}(\mathsf{ben}))$ holds and $R(\mathsf{val}(\mathsf{ben}), \mathsf{val}(\mathsf{ada}))$ fails; an out-of-vocabulary assertion such as `knows : ada = unknown` violates $\mathsf{Admissible}$ and is rejected by the reader (`E_CLASS`).

- [Statement](https://github.com/CMZN-Consulting/typify/blob/2f698800995a39f334ed2d3f66d6dc1baa0ec21c/lean/TypifyMetalogic/OntologyStatement.lean)
- [Proof](https://github.com/CMZN-Consulting/typify/blob/2f698800995a39f334ed2d3f66d6dc1baa0ec21c/lean/TypifyMetalogic/OntologyProof.lean)
