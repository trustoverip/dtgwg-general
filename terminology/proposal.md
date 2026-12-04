# Proposal: one home per term, in GitHub with Spec-Up-T

## The rule

Every term has exactly one owner: the group whose layer it belongs to. Only the owner defines it. Everyone else links
to it (`[[xref]]`) or copies it in unchanged (`[[tref]]`) and adds a usage note. Words that collide get qualified names
(for example "trust registry", "Type URI registry"). The bare word then becomes a usage note that points to them.

## Scope, and reusing prior work

**One scope for the whole working group.** eSSIF-Lab's
[Terminology pattern](https://essif-lab.github.io/framework/docs/terms/pattern-terminology) (marked work in progress)
names what this rule needs:
- terms are "scoped (which software engineers call 'namespaces')";
- "every pair (scope, term) refers to precisely one definition";
- each scope is curated by a single "terms-community".

The proposal is that the **DTG glossary is one scope**, curated by the DTGWG as its terms-community. It covers the
whole VTI stack (Credentials, Trust Tasks, ZKP, VTI, r-cards, agent names) and the WG's other work (HTX, RAHP). A
task force can still own a term inside that scope, but nobody gives the same word a second meaning in it. A new term
proposal states which scope it is for: DTG-wide, layer-specific, or one that belongs in the ToIP Main Glossary.

**Reuse before inventing.** Before defining a term, check what ToIP and eSSIF-Lab have already settled. eSSIF-Lab's
[pattern list](https://essif-lab.github.io/framework/docs/essifLab-pattern-list) marks three patterns as stable:
- [Parties, Actors and Actions](https://essif-lab.github.io/framework/docs/terms/pattern-party-actor-action): party,
  actor, agent, principal, and the difference between acting on behalf of, working for and owning;
- [Guardianship](https://essif-lab.github.io/framework/docs/terms/pattern-guardianship): guardian and dependent as roles;
- [Jurisdictions](https://essif-lab.github.io/framework/docs/terms/pattern-jurisdiction).

Others are less mature. Mandates, Delegation and Hiring is still "an idea", so there the DTG's VDC and VAC work is new,
and could be offered back to ToIP.

## Where each term lives

| Kind of term | Defined in | In the DTG glossary as | Approved by |
|---|---|---|---|
| Credential layer | `dtgwg-cred-spec` | `cred-*.md`, a `[[tref]]` | Credentials TF |
| Exchange layer | `dtgwg-trust-tasks-spec` | `tt-*.md`, a `[[tref]]` | Trust Tasks TF |
| Proof layer | `dtgwg-zkp-spec` | `zkp-*.md`, a `[[tref]]` (only terms other groups use) | ZKP TF |
| Infrastructure layer | `dtgwg-vti-spec` | `vti-*.md`, a `[[tref]]` | VTI editors |
| Human layer | the DTG glossary | `htx-*.md`, a `[[def]]` | HTX TF |
| Assurance and risk | the DTG glossary | `rahp-*.md`, a `[[def]]` | RAHP TF |
| Shared terms and usage notes | the DTG glossary | `dtg-*.md`, a `[[def]]` | Glossary editors, with the groups concerned |
| Cross-ToIP (entity, party, actor, principal…) | ToIP Main Glossary | `toip-*.md`, a `[[tref]]` with a DTG note | ToIP Concepts and Terminology WG |

The file prefixes are a convention, not a Spec-Up-T feature. A CODEOWNERS file can match them, so the owning task force
reviews every change to its terms.

## Steps

1. **Agree the rule and the owner table** at a DTGWG meeting.
2. **Set up [`trustoverip/vti-glossary`](https://github.com/trustoverip/vti-glossary)** (created on 4 December 2026) from the Spec-Up-T starter pack. Seed it from the Credentials terms folder,
   which is the most current set, not from the Google Doc. Freeze the Google Doc with a pointer to the new repository.
3. **Turn copies into references.** The Credentials terms folder repeats most of the DTG Glossary. Each specification
   keeps only the terms it owns, and links to the rest.
4. **Add usage notes and a crosswalk page:**
   - one usage note for each word that collides;
   - one crosswalk row for each concept, with a column for each layer. [register.csv](register.csv) is the starting
     point.
5. **Connect every specification** by adding the glossary to `external_specs` in `specs.json`.
   - ZKP already does this with Credentials.
   - Credentials, Trust Tasks and VTI reference only the ToIP Main Glossary today.
   - VTI's terminology section already expects component glossaries to be added "as the normative references to them
     are settled".
6. **Change process:**
   - a "term proposal" issue form (term, owner, layer, sources, collisions checked);
   - a label for each task force;
   - CODEOWNERS review;
   - a small GitHub Actions check that lists any term defined in more than one repository. Spec-Up-T has no conflict
     check of its own.
7. **Pin versions.**
   - Collect external references on a schedule.
   - Freeze a glossary snapshot at each milestone.
   - Each specification states the minimum glossary version it relies on.
8. **Bring the readers in.** The white paper's next version, HTX patterns and the RAHP toolkit link to glossary entries
   instead of restating them.

## Options considered

- **Make the Credentials specification the glossary.** It already holds most terms, but this would put HTX, Trust
  Tasks, ZKP and VTI terms under the Credentials TF.
- **Put everything in the ToIP Main Glossary.** This is the right long-term home for terms used beyond DTG, but it is
  broad and slow. Instead, promote mature terms to it and tref them back.
- **Keep the Google Doc.** It has no owner and no review process, and it is ten months behind the specifications.

## To test before step 2

- Does a tref of a term that is itself a tref render correctly?
- Does a local note below a tref work in the current Spec-Up-T release?
- Which form should `external_specs` take? The DTG repositories use the object form, with `gh_page`, `url` and
  `terms_dir`.
- Does the Word export stay readable once it is opened as a Google Doc?

## Contributing with or without GitHub

GitHub stays the single master copy. Nobody has to use GitHub to take part.

| Who | Where they work | How it reaches the glossary |
|---|---|---|
| Readers | The web glossary on GitHub Pages, rebuilt on every change | Nothing needed |
| People comfortable with GitHub | Term files, GitHub's web editor, or the Spec-Up-T Editor in the browser | A pull request, reviewed by the owning task force |
| People who prefer Google Docs | A dated Google Doc made from each frozen version, open for comments during a review round | A comment steward opens a GitHub issue for each comment and records who raised it |
| Anyone proposing a new term | A GitHub issue form, or a simple web form for people without a GitHub account | Becomes a term-proposal issue |

What ToIP tooling offers today:
- **GitHub Pages:** built into Spec-Up-T. The ToIP Main Glossary is published this way.
- **An editable wiki:** no longer supported. The `ctwg` wiki tooling was archived in 2022, and ToIP moved term
  management to Spec-Up-T in 2025.
- **Google Docs:** one way only. Spec-Up-T exports a Word file, which opens as a Google Doc. Nothing brings comments
  back automatically, which is why a steward is needed. Make a new Doc for each round rather than overwriting one, so
  that comments are not lost.

## Decisions needed

1. Does the working group adopt one home per term in `vti-glossary`? Who are its editors?
2. Does each task force agree to own only its own terms, and to link to the rest?
3. Who is the comment steward for Google Doc review rounds?
4. Will the next version of the white paper use the glossary wording for the VDC, the VMC, persona and principal?
5. Will VTI rename its DID classes, so that they do not reuse the retired names?
