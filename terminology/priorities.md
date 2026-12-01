# Why terminology matters now, and where to start

Four specifications are in working draft, implementations are being built, pilots are starting, and the white paper is
in circulation. Divergence fixed now costs edits. Divergence fixed after pilots costs migrations.

## Impacts of divergence

**1. Conformance and assurance testing.** A conformance test turns a requirement sentence into a pass or fail check.
If a term in that sentence means different things in different documents, two test authors write different tests, and
both can claim conformance. Many requirement sentences rest on terms that diverge. Below is the number of requirement
lines that contain each term, a rough count:

| Term | Credentials | Trust Tasks | ZKP | What diverges |
|---|---|---|---|---|
| party | 38 | 81 | 6 | Three meanings across groups |
| issuer | 41 | 30 | 7 | Trust Tasks: the producer of any document, including a holder sending a presentation |
| authority | 25 | 37 | 0 | Credentials: what a subject may do as itself (VAC). Trust Tasks: also "the changing authority" and URI authority |
| delegation | 22 | 9 | 4 | Credentials: a VDC is delegation, not authority. White paper: a VDC "delegates authority" |
| registry | 10 | 31 | 4 | Three different registries |
| binding | 19 | 41 | 3 | Transport binding, task context binding, presentation binding |
| scope | 33 | 8 | 6 | Correlation scope and authority scope in the same specification |

Assurance asks whether the system protects people. The places where people can be harmed are where terms diverge most:
- who is responsible when an agent acts;
- who holds the keys;
- who can act for someone who cannot.

**2. Interoperability.** Two implementations that each follow "the specification" will not connect if a shared word
names different things where they meet. **Registry** is the clearest case:
- Trust Tasks: a registry of Type URIs and reserved response types.
- Credentials and the white paper: trust registries that publish anchors, members and policies, queried with TRQP.
- ZKP: a verification registry of independent reproductions, and registries that publish set roots. The interface for
  those is still open.

Other words that collide where implementations meet:
- **issuer**;
- **member**: a JSON member in Trust Tasks, a community member in Credentials;
- **witness**: five senses;
- the **taskContext** binding, which is being redesigned.

**3. Developers cannot build across the layers.** Each specification is well written inside its own scope. The doors
between them are where terms diverge or nothing is written yet:

| Door | Between | State |
|---|---|---|
| How a trust flow maps to a ceremony | HTX and Trust Tasks | Proposed; no rule, no owner |
| A credential cites the exchange that produced it (`taskContext`) | Credentials and Trust Tasks | Being redesigned (cred-spec #58) |
| A ZKP presentation carried in a trust task | Trust Tasks and ZKP | ZKP WG-07: "integration target, not demonstrated interoperability" |
| Where the identifier commitment lives | Credentials and ZKP | Proposed in ZKP (WG-14); no home in Credentials |
| What a registry exposes for a proof | ZKP and a trust registry owner | Open (ZKP ADR-001, T4) |
| Ceremony definitions; membership exchange and withdrawal | Trust Tasks and Credentials | Deferred; not written |

The VTI specification already has a place for these doors: its "composition-owned requirements", which "no single
component specification can establish". They can only be written once the terms they join mean the same thing on both
sides. A shared glossary with a crosswalk works as a Rosetta stone. Each group can keep its own words where it must, and
developers can see where they meet.

**Further impacts**
- **Security.** If implementers read a VDC as conferring authority, as the white paper says, they will grant more than
  was given. Credentials says the opposite: "a VDC therefore never widens what may be done".
- **Harm and accountability.** The white paper's principal is "the ultimate controller". Credentials' principal is the
  one "in whose name the acts would ultimately be performed". When these are different people (a guardian, an attorney,
  a custodial service), the first wording makes the person in whose name the acts happen disappear.
- **Governance.** A governance framework assigns duties to roles. If principal, guardian, delegate and governing body
  differ across specifications, a community cannot say who must do what.
- **Privacy and understanding.** "Persona" has several senses across the sources, so people may be told different things
  about who can link their identities. HTX cannot write one consistent pattern for what a person is agreeing to.
- **The public story.** The white paper is many implementers' first read. Where it differs from the specifications,
  pilots build the white paper's model.
- **AI-assisted development.** Coding assistants that read the specifications will merge conflicting meanings with
  confidence. Consistent terms and an explicit crosswalk keep them accurate.
- **Versions.** The DTG Glossary dates from January 2026, and ZKP pins Credentials 0.4.0 while Credentials is at 0.7.0.
  Without stated minimum versions, nobody can tell which meaning a document relies on.

## Priority clusters

- **P1:** divergence breaks conformance, interoperability or safety now.
- **P2:** divergence affects privacy and understanding, but the specifications mostly agree.
- **P3:** the term needs an entry but does not conflict.

### P1-X. The foundation: entity, party, actor, thing and role
*Party and entity, node and node type, governing body, role, subject.*

Every other cluster depends on who acts, for whom, and who answers for it.

- **What diverges:**
  - Credentials defines an entity as "a party that can participate…", which reverses the ToIP order (a party is a kind
    of entity).
  - "Party" has three meanings:
    - an entity with objectives and the say (ToIP, eSSIF-Lab);
    - an identified participant in a trust task (Trust Tasks);
    - anyone taking part, with or without an identifier (HTX).
  - DTG node types mix parties, the actors acting for them, and things.
  - The governing body appears as a party in some places, but it is a role.
- **DTG additions to settle:**
  - A VTC may be socially rather than legally mandated, with legal standing an attribute it asserts.
  - A natural thing can be a party where it is recognised.
- **Impacts:** 1, 2, and the harm and accountability, and governance, impacts above.
- **First step:** adopt the ToIP Main Glossary model (entity → party, actor, thing; role kept separate), say "protocol
  party" for the Trust Tasks sense, and propose a reworded entity definition to the Credentials TF. Starting points are
  in the [README](README.md).

### P1-A. Acting for others
*Delegation and authority, principal, guardian, agent and trust agent, consent, where authority is held.*

- **VTI and Credentials conflict.** VTI says "delegation is expressed as an access control entry and by no other
  means". That leaves no place for the Credentials VDC. VTI holds authority in access control entries, where Credentials
  holds it in a VAC.
- **The white paper's VDC "delegates authority",** where Credentials keeps the two strictly apart.
- **Principal:** controller (white paper), the one in whose name acts happen (Credentials), and possibly a software
  agent (VTI).
- **Guardian** has three senses.
- **First step:** a one-page crosswalk for principal, controller, delegate, agent and guardian, based on the Credentials
  definitions and agreed by Credentials, Trust Tasks, VTI, HTX and RAHP.

### P1-B. Registries, anchors and governance
*Registry, trust anchor, founder and initiator, recognition and listing.*

**First step:** give every registry a qualified name (trust registry, Type URI registry, verification registry), and
decide who owns the registry interface that ZKP proofs need.

### P1-C. Joining, membership, vouching and witnessing
*Joining, vouching, witness, invitation, trust community, member, proof of personhood.*

- **What diverges:**
  - The white paper says only a VTC or VTN can issue a VMC. Credentials also requires a member-issued VMC, as the
    member's consent.
  - Is a VRC a vouch? The white paper says it is. ZKP says that "is the community's reading under its rules".
- **Why now:** the first pilot's admission proof is being built on these terms.
- **First step:** adopt ZKP's vouching rule in the glossary, and add a usage note for witness.

### P1-D. Seams between specifications
*Flow, step, ceremony, outcome, binding, issuer and producer, gate.*

- **Why now:** these are the doors above, and three of them have decisions open.
- **First step:** the flow-to-ceremony rule (HTX with Trust Tasks), and one outcome map that lines up Trust Tasks'
  verdicts, ZKP's four outcomes and HTX's outcome states.

### P1-H. Assurance and risk vocabulary
*Conformance and assurance, control, acceptance, risk and severity, the retired identifier types in RAHP data.*

- **What diverges:**
  - "Control" is a risk-reducing measure in RAHP, but key control everywhere else.
  - "Acceptance" means three different things.
  - No specification separates conformance from assurance.
- **RAHP's own records** use the retired M-, P-, R- and C-DID types
  ([dtgwg-rahp-tf#83](https://github.com/trustoverip/dtgwg-rahp-tf/issues/83)).
- **First step:** define conformance and assurance apart in the glossary.

### P2-E. Identity and correlation
*Persona, verifiable identifier, pseudonym, private channel, scope, context.*

Credentials and ZKP largely agree. The divergence is in the white paper ("public persona", "persona DID"), in HTX, and
in VTI.

**One item is P1:** VTI's DID classes (relationship, persona, service DID) reuse names that Credentials retired in
favour of a declared correlation scope. VTI's "persona DID" is close to the opposite of the Credentials persona. The two
specifications sort DIDs along different axes, and both may be needed, but they should not share names.

### P2-F and P3-G
- **Evidence and disclosure (P2-F):** quick wins. ZKP's "does not establish" lists, its disclosure set and its adversary
  rule can be reused by HTX and RAHP.
- **Layer-specific vocabulary (P3-G):** terms that need an entry but do not conflict.

### Cross-cutting: versions
Each specification states the minimum version of each other specification, and of the glossary, that it relies on, as
ZKP already does for Credentials.

## Suggested order

1. **The entity model:** the foundation the other clusters rest on.
2. **Acting for others:** the highest risk of harm and over-privilege.
3. **Membership and vouching:** the first pilot depends on it.
4. **Seams:** the glossary records each decision as it lands.
5. **Assurance vocabulary:** RAHP can start without waiting for anyone.
6. **Registries:** needs an owner for the registry interface first.
7. **Version statements and the glossary repository** ([proposal.md](proposal.md)), so that each decision has one
   place to live.
