---
title: Citations
---

Every source cited across the wiki, grouped by page, in reading order. Inline
citations within each page link the same sources at the point they're used — this page
exists so the reading list can be scanned or followed up on without the surrounding
prose.

Each entry ends with its publication year. "Living doc" marks documentation sites and
repositories that are updated continuously rather than published once, and "n.d." marks
a source with no findable date. A `Dated` tag marks a source that is old for its area
and describes tools or examples that have since changed. Older sources used only for principles aren't flagged.

## Foundations, token architecture, design-to-code contract

- Murphy Trueman, [`design-system-ops`](https://github.com/murphytrueman/design-system-ops) — `knowledge-notes/*.md`, the primary source for Part 1 and most of Part 2's governance mechanics. Living doc.
- [Nathan Curtis, "Component Contracts and Schemas"](https://nathanacurtis.substack.com/p/component-contracts-and-schemas), 2026: `READY_FOR_DEV` handoff, keeping contracts current, and ADRs
- [Design Tokens Community Group, "Design Tokens Specification Reaches First Stable Version"](https://www.w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/), W3C, 2025: the 2025.10 stable release and the tools that read it
- [Figma, "Control opacity at scale"](https://www.figma.com/release-notes/?title=control-opacity-at-scale), release notes, 2026: opacity on color variables without detaching
- [Tokens Studio, "Modified Colors"](https://docs.tokens.studio/manage-tokens/token-types/color/modified), living doc: alpha and mix modifiers, Pro only, resolved to hex on export to Figma
- [Design Tokens Community Group, "Design Tokens Format Module 2025.10"](https://w3c.github.io/cg-reports/design-tokens/CG-FINAL-format-20251028/), 2025: curly-brace aliases target whole tokens only
- [Design Tokens Community Group, "Design Tokens Color Module 2025.10"](https://w3c.github.io/cg-reports/design-tokens/CG-FINAL-color-20251028/), 2025: color value structure with optional alpha
- [Stuart Robson, "How Colour Works with the DTCG Design Tokens Color Module"](https://www.alwaystwisted.com/articles/a-design-tokens-workflow-part-17), Always Twisted, 2026
- [GitButler, design-core PR #47, "write colors aliased with their own opacity as color-mix"](https://github.com/gitbutlerapp/design-core/pull/47), 2026
- [figma/plugin-typings issue #381, "opacity on a translucent color source is … silently ignored"](https://github.com/figma/plugin-typings/issues/381), 2026
- Alla Kholmatova, *Design Systems: A Practical Guide to Creating Design Languages for Digital Products* (O'Reilly, 2017)
- [Jina Anne, "Design Systems are for People"](https://www.aiga.org/inspiration/talks/jina-anne-design-systems-are-for-people), AIGA, n.d.
- [Marianne Ashton-Booth, "From Silos to Systems"](https://marianneashtonbooth.com), UXDX Berlin talk: communication and stakeholder influence as functions of a viable design system (Core Concepts), 2026

## Token naming

- [Nathan Curtis, "Naming Tokens in Design Systems"](https://nathanacurtis.substack.com/p/naming-tokens-in-design-systems-9e86c7444676), 2020 `Dated` — predates Figma variables and DTCG resolver files, and treats mode as a naming level; cited for the taxonomy levels, completeness, local-to-global promotion, and polyhierarchy
- [Nathan Curtis, "Reimagining a Token Taxonomy"](https://nathanacurtis.substack.com/p/reimagining-a-token-taxonomy-462d35b2b033), 2022: the Badge and Alert mismatch, the overbroad interactive token, and FigJam dot voting
- [Murphy Trueman, "Why design system naming feels impossible"](https://blog.murphytrueman.com/p/why-design-system-naming-feels-impossible), 2025: trust and friction, abbreviations, and the decision log
- Murphy Trueman, `design-system-ops` — [`knowledge-notes/token-architecture.md`](https://github.com/murphytrueman/design-system-ops/blob/main/knowledge-notes/token-architecture.md), living doc: the `category.role.variant.state` path
- Murphy Trueman, `design-system-ops` — [`skills/token-audit/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/token-audit/SKILL.md), living doc: convention consistency, ambiguity flags, platform suffixes, and orphan tokens
- [Romina Kavcic, "50 design token files, one problem: your agents can't read the meaning"](https://learn.thedesignsystem.guide/p/50-design-token-files-one-problem), 2026: eight names for one role, agents blending conventions, the brand-crimson test, and semantic token counts
- [Romina Kavcic, "Name and get your tokens in 5 seconds"](https://learn.thedesignsystem.guide/p/name-and-get-your-tokens-in-5-seconds), 2025: the generator's default segment order
- [Design System Tactics, "Token Naming Standards"](https://www.designsystemtactics.com/tactics/token-naming-standards), n.d.: how-to link for the term

## Accessible Colors

- [Nathan Curtis, "Color in Design Systems"](https://nathanacurtis.substack.com/p/color-in-design-systems-a1c80f65fa3), 2016 `Dated` — written against WCAG 2.0 and HSL-lightness naming, before perceptual color spaces like OKLCH were usable in CSS; cited for the principles (tested pairs, reversed pairings, few options)
- [Nathan Curtis, "Light & Dark Color Modes in Design Systems"](https://nathanacurtis.substack.com/p/light-dark-9f8ea42c9081), 2017: the Contrast Grid
- Murphy Trueman, `design-system-ops` — [`skills/theme-audit/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/theme-audit/SKILL.md), living doc: the WCAG 2.2 AA baseline, contrast on resolved values, wide-gamut and alpha handling, dark-mode elevation, and the brand-versus-feedback check
- Murphy Trueman, `design-system-ops` — [`skills/token-audit/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/token-audit/SKILL.md), living doc: color tokens a shipped theme doesn't redefine
- [Romina Kavcic, "50 design token files, one problem: your agents can't read the meaning"](https://learn.thedesignsystem.guide/p/50-design-token-files-one-problem), 2026: color token counts, the brand-crimson test, and Primer's LLM extension
- [Radix Colors, "Understanding the scale"](https://www.radix-ui.com/colors/docs/palette-composition/understanding-the-scale), living doc: the 12 steps and the APCA guarantee
- [Radix Colors, issue #41, "Inaccessible color combinations in light theme"](https://github.com/radix-ui/colors/issues/41), 2024: 283 pairs failing WCAG AA, and Vlad Moroz's reply on APCA and WCAG-safe hues
- [Radix Colors, issue #25, "Is there a preferred disabled color on the scale?"](https://github.com/radix-ui/colors/issues/25), 2022: no disabled step for solid fills
- [Radix Colors, issue #51, "Missing contrast, surface, indicator and track color values"](https://github.com/radix-ui/colors/issues/51), 2025: Radix Themes values outside the 12 steps
- [Carbon Design System, "Color: Overview"](https://carbondesignsystem.com/elements/color/overview/), living doc: tokens, roles, and values, and the layering model
- [Atlassian Design System, "Color"](https://atlassian.design/foundations/color), living doc: choosing a token instead of a shade, and WCAG AA contrast targets
- [Radix Colors, "Create a custom palette"](https://www.radix-ui.com/colors/custom), living doc: introduced with Radix Themes 3.0 in 2024
- [Maximilian Blazek, "Generating Accessible Colors for design systems … inspired by APCA!"](https://ubuntu.com/blog/generating-color-palettes-for-design-systems-inspired-by-apca), Canonical, 2025: WCAG's false positives and negatives, perceptual color spaces, spacing steps by contrast, and Canonical choosing WCAG
- [Vanilla framework, "Color settings"](https://vanillaframework.io/docs/settings/color-settings), living doc: Canonical's WCAG 2.2 AA target
- [W3C, "Web Content Accessibility Guidelines (WCAG) 2.2"](https://www.w3.org/TR/WCAG22/), 2023: color not the only signal

## Accessibility

- Murphy Trueman, `design-system-ops` — [`skills/accessibility-per-component/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/accessibility-per-component/SKILL.md), living doc: the five audit dimensions, the evidence rule, and the extended protocol for complex components
- Murphy Trueman, `design-system-ops` — [`sample-outputs/fixture-accessibility-per-component.md`](https://github.com/murphytrueman/design-system-ops/blob/main/sample-outputs/fixture-accessibility-per-component.md), living doc: the Tooltip sample audit
- Murphy Trueman, `design-system-ops` — [`skills/cicd-integration/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/cicd-integration/SKILL.md), living doc: automated accessibility scans in CI and what they can't cover
- [GOV.UK Design System, "Accessibility strategy"](https://design-system.service.gov.uk/accessibility/accessibility-strategy/), updated 2024: what the system can't guarantee, testing with assistive technology, the GDS 30% automated-testing figure, and research with disabled people
- [GOV.UK Design System, "Accessibility statement"](https://design-system.service.gov.uk/accessibility-statement), updated 2024: published known issues
- [Nathan Curtis, "'Accessible' Design Systems Don't Guarantee Accessible Products"](https://medium.com/eightshapes-llc/accessible-design-systems-dont-guarantee-accessible-products-3478e3a462ba), 2018: configure, compose, and customize as the adopter's three jobs, with Adam Rowe (Morningstar Design System) quoted on screen-reader testing
- [W3C, "Web Content Accessibility Guidelines (WCAG) 2.2"](https://www.w3.org/TR/WCAG22/), 2023
- [European Union, Directive (EU) 2019/882 (European Accessibility Act)](https://eur-lex.europa.eu/eli/dir/2019/882/oj), 2019 — applies from 28 June 2025
- [ETSI, EN 301 549 V3.2.1](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), 2021 — the EAA's harmonised standard, referencing WCAG 2.1 AA
- [Nathan Curtis, Directed Edges `specs`, "ADR 067: Element Behavior Roles via `anatomy.role`"](https://github.com/DirectedEdges/specs/blob/main/adr/067-anatomy-element-roles.md), 2026: roles as an authored fact, the three look-alike pills, and the `div`-plus-ARIA output without them
- [Nathan Curtis, Directed Edges `specs`, "ADR 068: Form Control and Field Plumbing Role Concepts"](https://github.com/DirectedEdges/specs/blob/main/adr/068-form-control-roles.md), 2026: control and part roles such as `label` and `errormessage`
- [Nathan Curtis, Directed Edges `specs`, "ADR 087: Behavior Actions via `anatomy.action`"](https://github.com/DirectedEdges/specs/blob/main/adr/087-behavior-actions.md), 2026: role versus action, and the alert's dismiss button
- [Directed Edges `specs`, `Anatomy.ts`](https://github.com/DirectedEdges/specs/blob/main/packages/schema/types/Anatomy.ts), living doc: the anatomy element shape, and role lists on composed instances

## Layout accessibility

- [Nathan Curtis, "Typography in Design Systems"](https://nathanacurtis.substack.com/p/typography-in-design-systems-6ed771432f1e), 2019: separating heading level from H tag
- [W3C, ARIA Authoring Practices Guide, "Landmark Regions"](https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/), living doc: keeping all content in landmarks, and labelling landmarks that repeat
- [W3C, "Understanding Success Criterion 1.3.2: Meaningful Sequence"](https://www.w3.org/WAI/WCAG22/Understanding/meaningful-sequence.html), living doc: matching code order to visual order, and CSS positioning as a failure
- [GOV.UK Design System, "Page template"](https://design-system.service.gov.uk/styles/page-template/), living doc: the skip link, header, main, and footer frame
- [Carbon Design System, "UI shell header: Accessibility"](https://carbondesignsystem.com/components/UI-shell-header/accessibility/), living doc: the built-in header region and skip link, and the one-time annotation per product
- [Carbon Design System, "Keyboard accessibility"](https://carbondesignsystem.com/guidelines/accessibility/keyboard/), living doc: the default navigation order and landmarks
- [Cloudscape Design System, "Building accessible experiences"](https://cloudscape.design/foundation/core-principles/accessibility/Building-accessible-experiences/), living doc: heading hierarchy, code order, and the app layout component
- [Cloudscape Design System, "Static dashboard"](https://cloudscape.design/patterns/general/service-dashboard/static-dashboard/), living doc: ordering dashboard content by importance, and its accessibility guidelines
- [Cloudscape Design System, "Configurable dashboard"](https://cloudscape.design/patterns/general/service-dashboard/configurable-dashboard/), living doc: letting users rearrange dashboard items
- Murphy Trueman, `design-system-ops` — [`skills/accessibility-per-component/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/accessibility-per-component/SKILL.md), living doc: the landmark-regions check for components that fill a page region

## Code Composition

- [Nathan Curtis, "Subcomponents"](https://medium.com/eightshapes-llc/subcomponents-753ce9f6600a), 2022
- [Nathan Curtis, "Slots in Design Systems"](https://nathanacurtis.substack.com/p/slots-in-design-systems), 2025
- [Nathan Curtis, "Configuration Collapse"](https://nathanacurtis.substack.com/p/configuration-collapse), 2026
- Brad Frost, *Atomic Design*, [Chapter 2](https://atomicdesign.bradfrost.com/chapter-2/), 2016 — atoms, molecules, organisms
- [Radix Primitives, "Composition"](https://www.radix-ui.com/primitives/docs/guides/composition), living doc — parts and the `asChild` pattern
- [Radix Primitives, "Dialog"](https://www.radix-ui.com/primitives/docs/components/dialog), living doc: the Dialog anatomy example
- [Workday Canvas Design System, "Compound Components"](https://github.com/Workday/canvas-kit/blob/master/modules/docs/mdx/COMPOUND_COMPONENTS.mdx), living doc: the compound Tabs example
- [MUI, "Button API"](https://mui.com/material-ui/api/button/), living doc: the `startIcon` slot prop
- [Radix Primitives, `create-context.tsx`](https://github.com/radix-ui/primitives/blob/main/packages/react/context/src/create-context.tsx), living doc: the error a part throws outside its parent
- [Kent C. Dodds, "How to use React Context effectively"](https://kentcdodds.com/blog/how-to-use-react-context-effectively), 2021: throwing when a context hook is used outside its provider
- [Braid Design System, "Layout"](https://seek-oss.github.io/braid-design-system/foundations/layout), living doc: layout components own all spacing between elements
- [React Spectrum, "Dialog"](https://react-spectrum.adobe.com/Dialog), living doc: Spectrum 2 Dialog slots, and `CustomDialog` for custom layouts

## Figma Composition

- [Nathan Curtis, "Architecting Subcomponents"](https://www.youtube.com/watch?v=NiDoqI_ZhvY), Schema by Figma, 2022
- [Figma, "Taking cues from code"](https://www.figma.com/blog/taking-cues-from-code/), 2022
- [story.to.design, "Subcomponents: How to make your design system more flexible"](https://story.to.design/blog/subcomponents-more-flexible-design-systems), 2022
- [fourzerothree.in, "Crafting Components with Subcomponents and Nested Instances"](https://www.fourzerothree.in/p/crafting-components-with-subcomponents), 2025
- [Nathan Curtis, "Component Contracts and Schemas"](https://nathanacurtis.substack.com/p/component-contracts-and-schemas), 2026: the 96-variant disabled example
- [Figma Learn, "Use slots to build flexible components in Figma"](https://help.figma.com/hc/en-us/articles/38231200344599-Use-slots-to-build-flexible-components-in-Figma), living doc: native slots, preferred instances, and what an instance can't change
- [Figma Learn, "The difference between slots, instance swaps, and variants"](https://help.figma.com/hc/articles/38741465279895), living doc: when to use each
- [Nathan Curtis, "Slots in Design Systems"](https://nathanacurtis.substack.com/p/slots-in-design-systems), 2025: preferred or permitted children
- [Murphy Trueman, "Slots and the control paradox"](https://murphytrueman.substack.com/p/slots-and-the-control-paradox), 2025: slots replacing the instance-swap workaround
- [Nathan Curtis, "The Sorry State of States"](https://medium.com/@nathanacurtis/the-sorry-state-of-states-89dd4668737e), 2024: disabled as its own variant property

## Specifications

- [Nathan Curtis, "Component Specifications"](https://medium.com/eightshapes-llc/component-specifications-1492ca4c94c), 2023: specs for teams who never meet, and the text wrapping (overflow) section
- [Nathan Curtis, "Components as Data"](https://medium.com/@nathanacurtis/components-as-data-2be178777f21), 2025: Figma as an output, and the raw color caught in data
- [Nathan Curtis, "Component Contracts and Schemas"](https://nathanacurtis.substack.com/p/component-contracts-and-schemas), 2026: the `size` enum, `READY_FOR_DEV`, and contract versus description
- [Nathan Curtis, "The EightShapes Specs Figma Plugin"](https://nathanacurtis.substack.com/p/the-eightshapes-specs-figma-plugin-2892f21adc96), 2023
- [Nathan Curtis, "What Specifications Leave Behind"](https://nathanacurtis.substack.com/p/what-component-specs-leave-behind), 2026: the hex-for-token loss and what specs can't carry yet
- [Nathan Curtis, Directed Edges `specs`, "ADR 067: Element Behavior Roles via `anatomy.role`"](https://github.com/DirectedEdges/specs/blob/main/adr/067-anatomy-element-roles.md), 2026: roles as an authored fact
- [Shane P Williams, "The Job Nobody Is Hiring For Yet"](https://designsystemscollective.substack.com/p/the-job-nobody-is-hiring-for-yet), 2026: Figma, Storybook, and production each authoritative for a different question
- [Romina Kavcic, "Gamechanger: Automatically sync design tokens from GitHub to Airtable"](https://learn.thedesignsystem.guide/p/gamechanger-automatically-sync-design), 2025: the repo as source, docs as a view
- [Murphy Trueman, "Your design system is fragmenting into agent files"](https://blog.murphytrueman.com/your-design-system-is-fragmenting-into-agent-files/), 2026: the Storybook Component Manifest
- [Nathan Curtis, "A Spec-first Component Authoring Harness"](https://nathanacurtis.substack.com/p/a-spec-first-component-authoring), 2026: the example that passed after its prop option was dropped, and the cross-file check

## Platform divergence

- [Nathan Curtis, "Finding Platform Balance in a Design System"](https://medium.com/eightshapes-llc/finding-platform-balance-in-a-design-system-47eaae48de98), 2015
- [Nathan Curtis, "Component Contracts and Schemas"](https://nathanacurtis.substack.com/p/component-contracts-and-schemas), 2026: contract versus description
- [Nathan Curtis, "Spec-Driven UI Component Development"](https://nathanacurtis.substack.com/p/spec-driven-ui-component-development), 2026: generated specs, authored requirements, and usage guidance as separate homes
- [Nathan Curtis, "Reimagining a Token Taxonomy"](https://medium.com/eightshapes-llc/reimagining-a-token-taxonomy-462d35b2b033), 2022
- [Wealthfront Engineering, "Building Wealthfront's multi-platform design system"](https://eng.wealthfront.com/2022/05/10/building-wealthfronts-multi-platform-design-system/), 2022: the desktop modal versus mobile bottom sheet split
- [React Spectrum, "DialogTrigger"](https://react-spectrum.adobe.com/react-spectrum/DialogTrigger.html), living doc: `type` and `mobileType` on one trigger

## UI audit

- [Brad Frost, "Conducting an Interface Inventory"](https://bradfrost.com/blog/post/conducting-an-interface-inventory/), 2015
- [18F Methods, "Interface audit"](https://methods.18f.gov/decide/interface-audit/), living doc
- [Obvious University, "How to audit a design system"](https://university.obvious.in/product-design/design-system/how-to-audit-a-design-system), updated 2024
- [Nielsen Norman Group, "How to Conduct a Heuristic Evaluation"](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/), 2023
- [Clearly Design, "Audit before you scaffold: meeting projects where they are"](https://clearly.design/articles/ai-ready-ds-3-design-system-audit), 2026

## Pilot strategy & launch prioritization

- [Dan Mall](https://danmall.com), living doc — Superfriendly; primary site for the pilots-and-scorecards methodology cited below via secondary write-ups
- [Dan Mall, via UXPin, "On Design Systems: Dan Mall of Superfriendly"](https://www.uxpin.com/studio/blog/design-systems-dan-mall-superfriendly/), 2017
- [Dan Mall, scorecard reproduced by Obvious University, "How to run a design system pilot"](https://university.obvious.in/product-design/design-system/how-to-run-a-design-system-pilot), updated 2024
- [Big Medium, "Design Systems: Pilots & Scorecards"](https://bigmedium.com/ideas/links/design-systems-pilots-scorecards.html), 2017 — summarizing Dan Mall's original pilots-and-scorecards article
- [Dan Mall, via NTT Data, "Design that scales: Unlocking design system success with Dan Mall"](https://launch.nttdata.com/insights/design-that-scales-unlocking-design-system-success-with-dan-mall), 2025
- [Dan Mall, "Dan Mall: creating a sustainable design system practice,"](https://ellessmedia.com/csi/dan-mall/) Content Strategy Interviews, 2023
- [Ben Callahan, "Inside Out, or Outside In?"](https://bencallahan.com/inside-out-or-outside-in), 2023: poll of 53 practitioners on building foundations or patterns first
- [Design System Tactics, "System Champions and Advocates"](https://www.designsystemtactics.com/tactics/system-champions-and-advocates), n.d.: how-to link for the term

## Team models, decision governance, component lifecycle & contribution models

- [Murphy Trueman, "The bidirectional design system: When code talks back to design"](https://blog.murphytrueman.com/the-bidirectional-design-system/), 2025
- Murphy Trueman, `design-system-ops` — [`knowledge-notes/design-to-code-contract.md`](https://github.com/murphytrueman/design-system-ops/blob/main/knowledge-notes/design-to-code-contract.md) and [`executive-communication.md`](https://github.com/murphytrueman/design-system-ops/blob/main/knowledge-notes/executive-communication.md), living doc: service levels for the core team
- [Nathan Curtis, "Team Models for Scaling a Design System"](https://medium.com/eightshapes-llc/team-models-for-scaling-a-design-system-2cf9d03be6a0), 2015
- [Nathan Curtis, "The Fallacy of Federated Design Systems"](https://medium.com/@nathanacurtis/the-fallacy-of-federated-design-systems-23b9a9a05542), 2024
- [Nathan Curtis, "Designing a Systems Team"](https://nathanacurtis.substack.com/p/designing-a-systems-team-d22f27a2d81d), 2017: must, should, and could-have roles, and authority from both disciplines
- [Fleet handbook, "Product groups"](https://fleetdm.com/handbook/company/product-groups), living doc: DRI areas for designer, tech lead, and QA (product-team process)
- [Nathan Curtis, "Defining Design System Contributions"](https://medium.com/eightshapes-llc/defining-design-system-contributions-eb48e00e8898), 2020
- [Jina Anne, "The Salesforce Team Model for Scaling a Design System"](https://medium.com/salesforce-ux/the-salesforce-team-model-for-scaling-a-design-system-d89c2a2d404b), 2015 — Salesforce UX
- [Jina Anne, "Design Systems and Hybrids"](https://24ways.org/2017/design-systems-and-hybrids/), 24ways, 2017
- [Jina Anne, "There Is No Design System"](https://24ways.org/2019/there-is-no-design-system/), 24ways, 2019
- zeroheight, *Design Systems Report 2026* (147 practitioners) — [report.zeroheight.com](https://report.zeroheight.com)
- [Design System Tactics, "Choosing a Governance Model"](https://www.designsystemtactics.com/tactics/choosing-a-governance-model), n.d.: how-to link for the term
- [Design System Tactics, "Retire and Replace"](https://www.designsystemtactics.com/tactics/retire-and-replace), n.d.: how-to link for the term
- IBM Carbon — deprecation and migration-guide practice, cited as the standard reference for sunsetting. Living doc.
- Martin Fowler, *Refactoring: Improving the Design of Existing Code* (1999) — the rule of three, credited there to Don Roberts
- Chris Ballantine-Thomas, GOV.UK Design System, ["Iterating the GOV.UK Design System contribution model"](https://designnotes.blog.gov.uk/2023/05/31/iterating-the-gov-uk-design-system-contribution-model/), 2023
- [GOV.UK Design System, GitHub Discussions](https://github.com/alphagov/govuk-design-system/discussions), living doc: the community backlog category, which replaced the backlog repo in October 2026
- Brad Frost, *Atomic Design* (2016), Chapter 5 — Inayaili de León Persson's Canonical Vanilla Framework (modification/addition/removal decision tree); Alex Schleifer and Jina Bolton quotes; Nathan Curtis's "living, funded product" line
- [Cathy Dutton, "The Problem with Patterns,"](https://alistapart.com/article/problem-with-patterns/) A List Apart, 2018
- [Brad Frost, "A Design System Governance Process"](https://bradfrost.com/blog/post/a-design-system-governance-process/), 2019: snowflakes as one-off product components on the product team's backlog, tracked for later refactoring
- [Brad Frost, "The Design System Ecosystem"](https://bradfrost.com/blog/post/the-design-system-ecosystem/), 2023: the recipe layer, product-owned recipe libraries, and graduating a recipe into the core
- [GOV.UK Frontend, issue labels](https://github.com/alphagov/govuk-frontend/labels), living doc: `awaiting triage`, type, component, and priority labels
- [GOV.UK Design System, "Contribution criteria"](https://design-system.service.gov.uk/community/contribution-criteria/), living doc: useful and unique to propose; usable, consistent and versatile to publish; screenshots or links as evidence, evidence a replacement is better, and the versatile date input
- [GOV.UK Design System, "Removing the 'Experimental' tag" (issue #3194)](https://github.com/alphagov/govuk-design-system/issues/3194), 2023: no Experimental tag removed since 2018, so the tag was dropped
- [Ness Grixti, "Rethinking Contribution: Lessons from the Messy Middle of Design Systems"](https://nessgrixti.com/articles/rethinking-contribution-lessons-from-the-messy-middle-of-design-systems/), 2025
- [Design System Tactics, "RACI"](https://www.designsystemtactics.com/tactics/raci), 2025
- [Design System Tactics, "Influence Mapping"](https://www.designsystemtactics.com/tactics/influence-mapping), n.d.: rings of influence around the system team, and noting champions, blockers, and who needs more engagement
- [DesignX, "Design System Governance: An Enterprise Guide"](https://designx.co/design-system-governance-enterprise/), n.d.
- [Ben Callahan, "Design System Team Makeup"](https://bencallahan.com/design-system-team-makeup), 2023: poll of 60 practitioners on team size and missing roles

## Product ownership

- [Nathan Curtis, "A Design System isn't a Project. It's a Product, Serving Products."](https://nathanacurtis.substack.com/p/a-design-system-isn-t-a-project-it-s-a-product-serving-products-74dcfffef935), 2016: no funded persistence after launch
- [Nathan Curtis, "Roadmaps for Design Systems"](https://nathanacurtis.substack.com/p/what-s-will-your-design-system-deliver-4b81d41be0d4), 2015: now/next/later, leaving out the detail, and the responsive-images example
- [Nathan Curtis, "Design System Leader(s) & Manager(s)"](https://nathanacurtis.substack.com/p/design-system-leader-s-manager-s-3bfa49d79883), 2017: the Systems Lead's three hats
- [Nathan Curtis, "Design Systems Support"](https://nathanacurtis.substack.com/p/design-systems-support), 2020: case categories, intake fields, first response versus resolution, triage locations, the sample refusal, and the support-time estimate
- [Nathan Curtis, "Using Jira for Design Systems"](https://nathanacurtis.substack.com/p/using-jira-for-design-systems-10ec31c3327e), 2019: per-step stories, epic types, versions as buckets, review sub-tasks, and the Dialog proposal (Morningstar)
- [Nathan Curtis, "Design System Features, Step-by-Step"](https://nathanacurtis.substack.com/p/system-features-step-by-step-e69c90982630), 2017: owner and definition of done per step, and steps that close in order
- [GOV.UK Design System, "Language navigation component: MVP and exploration"](https://github.com/alphagov/govuk-design-system/issues/5322), 2026: a cycle epic with sub-issues across two repos
- [GOV.UK Frontend, "Release v6.7.0"](https://github.com/alphagov/govuk-frontend/issues/7663), 2026: the templated release epic
- [GOV.UK Design System team playbook, "How we prioritise"](https://team-playbook.design-system.service.gov.uk/how-we-work/how-we-prioritise/), living doc: the three question sets
- [GOV.UK Design System team playbook, "Delivery cycle"](https://team-playbook.design-system.service.gov.uk/how-we-work/delivery-cycle/), living doc: three-week cycles plus a reflection week, started January 2024
- [GOV.UK Design System team playbook, "Decision making techniques"](https://team-playbook.design-system.service.gov.uk/guides/decision-making-techniques/), living doc: MoSCoW, the accountable decision maker, and recorded rationale
- [GOV.UK Design System team playbook, "Daily support responsibilities"](https://team-playbook.design-system.service.gov.uk/support/support-responsibilites/), updated 2023: the support rota and pausing sprint work
- [GOV.UK Design System, "Roadmap"](https://design-system.service.gov.uk/community/roadmap/), updated 2026: three horizons and undated future plans
- [UXPin, "Advice to New Design System Managers from 5 Experts"](https://www.uxpin.com/studio/blog/advice-to-new-design-system-managers/), 2023: Nina Jurcic on the manager as Product Owner, expanding the most-used components, and saying no
- [Nord Design System, "Backlog Prioritization"](https://nordhealth.design/backlog-prioritization-model), living doc: the impact/effort 2×2 and the PM's role
- [Nord Design System, "Support"](https://nordhealth.design/resources/support/), living doc: "as time permits" and weekly office hours
- [GitLab Pajamas, "Contributing"](https://design.gitlab.com/contribute/contributing), updated 2026: core, extended, and out-of-scope classification, and support levels
- [GitLab Handbook, "Product Designer Priorities and Capacity Management"](https://handbook.gitlab.com/handbook/upstream-studios/product-design/workflow/capacity-management/), living doc: the must/should/nice order and issue weights
- [Fleet handbook, "Product design"](https://fleetdm.com/handbook/product), living doc: unpacking requests within a week, and the three-line request summary
- [Fleet handbook, "Product groups"](https://fleetdm.com/handbook/company/product-groups), living doc: the four gate criteria, core versus context, "not now," the one-business-day notice, and continuous flow instead of sprints

## Onboarding adopters

- Murphy Trueman, `design-system-ops` — [`skills/onboarding/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/onboarding/SKILL.md), living doc: the shared core and role sections, the first two weeks, and marking team policies to confirm
- [Ness Grixti, "Wise Design System Onboarding"](https://nessgrixti.com/portfolio/wise-design-onboarding/), n.d. — the self-serve Figma course

## System Maturity

- [Huei-Hsin Wang, "Design-System Maturity: A 6-Dimension Framework,"](https://www.nngroup.com/articles/design-system-maturity/) Nielsen Norman Group, 2026
- [Ben Callahan, "A Maturity Model for Design Systems"](https://sparkbox.com/foundry/design_system_maturity_model), Sparkbox Foundry, 2021: grassroots vs. top-down origins and the mandate warning
- [Design System Tactics, "Maturity Assessment"](https://www.designsystemtactics.com/tactics/maturity-assessment), n.d.: Ness Grixti's tactic, credited to Callahan's book *Maturing Design Systems*

## System Principles

- [Alla Kholmatova, *Design Systems*, Chapter 2 "Design Principles" (free sample)](https://smashingmagazine.com/provide/design-systems-chapter-2.pdf), Smashing, 2017: the four qualities of effective principles, TED, FutureLearn, Salesforce, Medium, Atlassian, Airbnb and Spotify examples, and Dan Mall's Material Design quote
- [Design System Tactics, "Hypothesis statement"](https://www.designsystemtactics.com/tactics/hypothesis-statement), n.d.: Ness Grixti's fill-in hypothesis sentence
- [Design System Tactics, "System Vision"](https://www.designsystemtactics.com/tactics/system-vision), n.d.: statements from the future, three or five years out
- [Design System Tactics, "Crafting System Principles"](https://www.designsystemtactics.com/tactics/crafting-system-principles), n.d.: clustering for tensions, voting down to three to five, and testing principles on edge cases with AI

## Rigidity and Flexibility

- [Design System Tactics, "Rigidity vs Flexibility Mapping"](https://www.designsystemtactics.com/tactics/rigidity-vs-flexibility-mapping), n.d.: Ness Grixti's tactic, credited to Callahan's book *Maturing Design Systems*; four system areas, re-plotting, and turning positions into principles
- [Murphy Trueman, "Slots and the control paradox"](https://murphytrueman.substack.com/p/slots-and-the-control-paradox), 2025: the rigid and loose failure modes, what stays locked, and Brad Frost's and Nathan Curtis's quotes
- [Ben Callahan, "Design System Deviation is a Signal"](https://bencallahan.com/design-system-deviation-is-a-signal), 2025: deviation as evidence of a problem

## Fostering contribution

- [Amy Hupe, "5 Lessons on Enabling Design System Contribution"](https://amyhupe.co.uk/articles/5-lessons-on-enabling-design-system-contribution/), 2019
- [Inayaili de León, "Design Systems: How to Foster Participation,"](https://www.youtube.com/watch?v=6xZHHHgTt9A) Design Systems London, 2018
- [Ness Grixti, "Rethinking Contribution: Lessons from the Messy Middle of Design Systems"](https://nessgrixti.com/articles/rethinking-contribution-lessons-from-the-messy-middle-of-design-systems/), 2025
- zeroheight, *Design Systems Report 2026*
- [Ben Callahan, "Fixing Design System Contribution"](https://bencallahan.com/fixing-design-system-contribution), 2023: poll of 34 practitioners on contribution volume and barriers

## Component QA

- [Nathan Curtis, "Component QA in Design Systems"](https://nathanacurtis.substack.com/p/component-qa-in-design-systems-b18cb4decb9c), 2017 `Dated` — browser examples name IE; cited for the eight check areas, a predictable reviewer role, not gating on usability testing, and separating test artifacts from docs
- [Nathan Curtis, "Component Testing Plans"](https://nathanacurtis.substack.com/p/component-testing-plans-face830d7e44), 2019 `Dated` — tool examples (IE11, BackstopJS) are out of date; cited for growing criteria per planning period and the translation stress cases
- [Nathan Curtis, "Testing Figma Components"](https://nathanacurtis.substack.com/p/testing-figma-components-a47fc978465f), 2022: three testing models, prerequisites, what asset testing checks, and how much polish is enough
- [Nathan Curtis, "Component Visual Test Cases"](https://nathanacurtis.substack.com/p/component-visual-test-cases-e501e2d21def), 2022: the five test case types and test cases beside the variant grid
- [Nathan Curtis, "The Figma Component Review"](https://nathanacurtis.substack.com/p/the-figma-component-review-f42114450b4d), 2022: Pass/Fail/Not Applicable, specific criteria, the four review steps, and no accessibility item
- [Nathan Curtis, "Doneness Matrices"](https://nathanacurtis.substack.com/p/doneness-matrices-c7f0a026365f), 2010: components as rows, criteria as columns

## API Design

- [Nathan Curtis, "Configuration Collapse"](https://nathanacurtis.substack.com/p/configuration-collapse), 2026
- [Supernova, "Building Durable Component APIs for Design Systems"](https://www.supernova.io/blog/building-durable-component-apis-for-design-systems), 2023
- [MUI, "API design approach"](https://mui.com/material-ui/guides/api/), living doc
- [Wealthfront Engineering, "Building Wealthfront's multi-platform design system"](https://eng.wealthfront.com/2022/05/10/building-wealthfronts-multi-platform-design-system/), 2022
- Murphy Trueman, `design-system-ops`, [`skills/metadata-schema-generator/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/metadata-schema-generator/SKILL.md), living doc: prohibited prop combinations
- [Murphy Trueman, "Slots and the control paradox"](https://murphytrueman.substack.com/p/slots-and-the-control-paradox), 2025: deciding what stays locked
- [W3C, ARIA Authoring Practices Guide, "Button Pattern"](https://www.w3.org/WAI/ARIA/apg/patterns/button/), living doc: toggle buttons and `aria-pressed`
- [W3C, ARIA Authoring Practices Guide, "Tabs Pattern"](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/), living doc: `aria-selected` on the active tab
- [W3C, ARIA Authoring Practices Guide, "Radio Group Pattern"](https://www.w3.org/WAI/ARIA/apg/patterns/radio/), living doc: `aria-checked` on each radio, one checked per group
- [Radix Primitives, "Toggle"](https://www.radix-ui.com/primitives/docs/components/toggle), living doc: `pressed` and `onPressedChange`
- [Radix Primitives, "Toggle Group"](https://www.radix-ui.com/primitives/docs/components/toggle-group), living doc: `value` and `onValueChange` on the group
- [React Aria, "ToggleButton"](https://react-spectrum.adobe.com/react-aria/ToggleButton.html), living doc: the `isSelected` boolean
- [React Aria, "TagGroup"](https://react-spectrum.adobe.com/react-aria/TagGroup.html), living doc: `selectedKeys` on the group
- [MUI, "ToggleButton API"](https://mui.com/material-ui/api/toggle-button/), living doc: the `selected` prop
- [Nathan Curtis, Directed Edges `specs`, "ADR 067: Element Behavior Roles via `anatomy.role`"](https://github.com/DirectedEdges/specs/blob/main/adr/067-anatomy-element-roles.md), 2026: a checkbox's selected state emitted as `aria-selected`
- [Nathan Curtis, "The Sorry State of States"](https://medium.com/@nathanacurtis/the-sorry-state-of-states-89dd4668737e), 2024: error with disabled as a design question

## Property Naming

- [Nathan Curtis, "Crafting Component API, Together"](https://medium.com/eightshapes-llc/crafting-ui-component-api-together-81946d140371), 2021 `Dated` — predates Figma's boolean, text, and instance-swap properties (2022) and slots; cited for the principles, with tool details from Curtis's 2026 posts
- [Nathan Curtis, "Code Only" Props in Figma](https://nathanacurtis.substack.com/p/code-only-props-in-figma), 2026
- [Nathan Curtis, "Component Contracts and Schemas"](https://nathanacurtis.substack.com/p/component-contracts-and-schemas), 2026: `READY_FOR_DEV` in place of a handoff meeting
- [Supernova, "Building Durable Component APIs for Design Systems"](https://www.supernova.io/blog/building-durable-component-apis-for-design-systems), 2023: consistent names and the `src`/`image` exception
- [MUI, "API design approach"](https://mui.com/material-ui/guides/api/), living doc: boolean naming and defaults, boolean vs. enum
- [Figma, "Taking cues from code"](https://www.figma.com/blog/taking-cues-from-code/), 2022
- [Figma Learn, "Apply changes to instances"](https://help.figma.com/hc/en-us/articles/360039150733-Apply-changes-to-instances), living doc: which overrides carry across variants and instance swaps
- [Figma Learn, "Swap components and instances"](https://help.figma.com/hc/en-us/articles/360039150413-Swap-components-and-instances), living doc: swapping from the Assets panel keeps only text overrides
- [Figma Learn, "Use slots to build flexible components in Figma"](https://help.figma.com/hc/en-us/articles/38231200344599-Use-slots-to-build-flexible-components-in-Figma), living doc: one slot property across variants
- [Nathan Curtis, Directed Edges `specs`, "ADR 066: Lossless key formatting"](https://github.com/DirectedEdges/specs/blob/main/adr/066-lossless-key-formatting.md), 2026: what converting layer names to keys loses, and the safe character set
- [Nathan Curtis, Directed Edges `specs`, "ADR 058: Collapsing Wrapped Primitives"](https://github.com/DirectedEdges/specs/blob/main/adr/058-wrapper-collapse.md), 2026: unstyled wrapper frames dropped from the spec
- [Murphy Trueman, "What your components look like as data"](https://blog.murphytrueman.com/what-your-components-look-like-as-data/), 2026: descriptive layer names and enum properties
- [Nathan Curtis, "The Sorry State of States"](https://medium.com/@nathanacurtis/the-sorry-state-of-states-89dd4668737e), 2024: ten Figma kits vs. their code, splitting prop-driven states from interaction states
- [Nathan Curtis, "Analysis of Variants"](https://nathanacurtis.substack.com/p/analysis-of-variants-9e440c30b93e), 2025: invalid configurations read from a Figma asset

## Usability

- [Murphy Trueman, "Why your components break in production (and how to fix it)"](https://blog.murphytrueman.com/p/api-driven-design-systems), 2025: the five states, data contracts, and containing errors
- [Murphy Trueman, "Every component in your design system is a promise"](https://blog.murphytrueman.com/every-component-in-your-design-system-is-a-promise/), 2026: the untyped `variant` prop and its typed alternative
- [Carbon Design System, "Overflow content"](https://carbondesignsystem.com/patterns/overflow-content/), living doc: where not to truncate, and "Show more" over fades
- [Alice Packard, "12 ways to make your Figma components more delightful to use"](https://www.alicepackarddesign.com/blog/12-ways-to-make-your-figma-components-more-delightful-to-use), 2022: the star-rating example, top-layer edits, overrides on swap, and auto layout guardrails
- [MUI, "API design approach"](https://mui.com/material-ui/guides/api/), living doc: spreading props to the root, forwarding `ref`, and controlled components
- [Nathan Curtis, "The Figma Component Review"](https://nathanacurtis.substack.com/p/the-figma-component-review-f42114450b4d), 2022: the review order and the palette-style example
- [Nathan Curtis, "Component Examples as Data"](https://nathanacurtis.substack.com/p/component-examples-as-data), 2026: the empty Card and ready-made examples
- [Nathan Curtis, "Configuration Collapse"](https://nathanacurtis.substack.com/p/configuration-collapse), 2026

## System inventory

- Murphy Trueman, `design-system-ops` — [`knowledge-notes/component-governance.md`](https://github.com/murphytrueman/design-system-ops/blob/main/knowledge-notes/component-governance.md), living doc: token-to-component coupling, composition mapping, cross-system dependencies, and the eight lifecycle stages
- Murphy Trueman, `design-system-ops` — [`skills/codebase-index/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/codebase-index/SKILL.md), living doc: the generated inventory with token bindings, the uses/usedBy graph, and the Tooltip example
- [Romina Kavcic, "Gamechanger: Automatically sync design tokens from GitHub to Airtable"](https://learn.thedesignsystem.guide/p/gamechanger-automatically-sync-design), 2025
- [Romina Kavcic, "Building an Agentic Flows Inventory in Airtable"](https://learn.thedesignsystem.guide/p/building-an-agentic-flows-inventory), 2025
- [Nathan Curtis, "Reimagining a Token Taxonomy"](https://nathanacurtis.substack.com/p/reimagining-a-token-taxonomy-462d35b2b033), 2022: the component audit sheet, the proposed-tokens sheet, and the Airtable preference
- [Nathan Curtis, "The Figma Component Review"](https://nathanacurtis.substack.com/p/the-figma-component-review-f42114450b4d), 2022: the status and version check
- [Nathan Curtis, "Planning a Design System Generation"](https://nathanacurtis.substack.com/p/planning-a-design-system-generation-ce4120393557), 2024: the dependency chain and the generation's doneness matrix
- [Nathan Curtis, "Doneness Matrices"](https://nathanacurtis.substack.com/p/doneness-matrices-c7f0a026365f), 2010: the definition and when not to use one

## Release management: versioning, changelogs & migration guides

- [Nathan Curtis, "Versioning Design Systems"](https://medium.com/eightshapes-llc/versioning-design-systems-48cceb5ace4d), 2018: SemVer, `1.0.0` as a commitment, tokens as a separate package, deprecation windows (Salesforce, Origami), side-by-side components and versioned doc URLs (Morningstar)
- [Nathan Curtis, "Visual Breaking Change in Design Systems"](https://nathanacurtis.substack.com/p/visual-breaking-change-in-design-systems-1e9109fac9c4), 2018: breaking-change rules for color, typography, and space
- [Atlassian Design System, "Release phases"](https://atlassian.design/release-phases), living doc: Early Access, Beta, General Availability, Intent to Deprecate, and Deprecated
- [Design Tokens Substack, "How to Manage Breaking Changes in Design Tokens"](https://designtokens.substack.com/p/how-to-manage-breaking-changes-in), 2026
- [zeroheight, "Handling breaking changes in a design system without causing chaos"](https://zeroheight.com/blog/handling-breaking-changes-in-a-design-system-without-causing-chaos/), 2026 — Shaun Bent
- [zeroheight, "Deprecating in design systems: When it's time to say goodbye"](https://help.zeroheight.com/hc/en-us/articles/36474257606555-Deprecating-in-design-systems-When-it-s-time-to-say-goodbye), n.d.
- [Carbon Design System, migration guide](https://v10.carbondesignsystem.com/help/migration-guide/design/), archived v10 docs, n.d. `Dated` — Carbon v11 replaced v10 in 2022
- [Keep a Changelog](https://keepachangelog.com), living doc
- [UXPin, "How to Create a Design System Changelog"](https://www.uxpin.com/studio/blog/how-to-create-a-design-system-changelog/), 2025
- [Nathan Curtis, "Design System Release Cadence"](https://medium.com/eightshapes-llc/design-system-release-cadence-2e3e6694ba21), 2018: the three mixes of code, docs, and toolkit releases, toolkit drift under continuous release, and the Adobe Spectrum quote
- [Changesets, "Technical Decisions"](https://github.com/changesets/changesets/blob/main/docs/guide/technical-decisions.md), living doc: a new peer dependency released as a major
- [GitLab Pajamas, "Breaking changes"](https://design.gitlab.com/get-started/uik-breaking-changes), updated 2026: a breaking change as anything a designer must act on after updating
- [Design System Tactics, "Migration Guides"](https://www.designsystemtactics.com/tactics/migration-guides), n.d.: how-to link for the term

## Migration guides

- [Design System Tactics, "Migration Guides"](https://www.designsystemtactics.com/tactics/migration-guides), n.d.: the old-to-new map, effort labels and per-team scans, and the edge cases a codemod leaves; also the how-to link for the term
- [GOV.UK Frontend, "Release v6.0.0"](https://github.com/alphagov/govuk-frontend/releases/tag/v6.0.0), 2026: colour tables with suggested replacements, "Previously" and "Now" code for renamed tag classes, and the type-scale testing line
- [GOV.UK Frontend, "Release v5.10.0"](https://github.com/alphagov/govuk-frontend/releases/tag/v5.10.0), 2025: brand refresh steps split by setup, and checking hand-written HTML against the website's examples
- Murphy Trueman, `design-system-ops` — [`skills/change-communication/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/change-communication/SKILL.md), living doc: what a guide includes, the direct notice, the follow-up schedule, leading with the change, and telling designers
- Murphy Trueman, `design-system-ops` — [`skills/token-migration-agent.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/token-migration-agent.md), living doc: the old token as a deprecated alias in a minor release, removal in the next major, and the deprecate-after-migration mistake
- Murphy Trueman, `design-system-ops` — [`skills/codemod-generator/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/codemod-generator/SKILL.md), living doc: codemods for mechanical changes, and token renames in CSS-in-JS as the usual leftover
- [Atlassian Design System, llms.txt](https://atlassian.design/llms.txt), living doc: listed codemods, including the Avatar `xsmall` to `xxsmall` migration

## Code library releases

- [Nathan Curtis, "Dealing with Dependencies Inside Design Systems"](https://nathanacurtis.substack.com/p/dealing-with-dependencies-inside-design-systems-aa6ce2cf7bc3), 2018 `Dated` — the Atlaskit release wizard and Sketch plugins describe 2018 tooling; cited for dependents, per-dependent bumps, and release order
- [Atlassian Design System, "Atlassians"](https://atlassian.design/get-started/develop/atlassians), living doc: deprecation notices from the ESLint plugin
- [Atlassian Design System, "With AI"](https://atlassian.design/get-started/with-ai), living doc: the internal agent skill, the public CLI and MCP server
- [Atlassian Design System, llms.txt](https://atlassian.design/llms.txt), living doc: deprecated packages, replacements, and codemods for language models
- [Changesets, "Writing changesets"](https://github.com/changesets/changesets/blob/main/docs/guide/writing-changesets.md), living doc: what a changeset contains and migration steps for majors
- [Changesets, "Technical Decisions"](https://github.com/changesets/changesets/blob/main/docs/guide/technical-decisions.md), living doc: combined bumps, dependents bumped as patches, and peer dependencies as majors
- [Changesets, "Automating Changesets"](https://github.com/changesets/changesets/blob/main/docs/guide/automating.md), living doc: version pull requests and trusted publishing
- [Changesets, "Prereleases"](https://github.com/changesets/changesets/blob/main/docs/guide/prereleases.md), living doc: prerelease mode, tags, and its warnings
- [Changesets, "Snapshot Releases"](https://github.com/changesets/changesets/blob/main/docs/guide/snapshot-releases.md), living doc: test builds and the missing-tag risk
- [npm Docs, "npm-dist-tag"](https://docs.npmjs.com/cli/v12/commands/npm-dist-tag), updated 2025: `latest` as the default install and tags with no special meaning
- [npm Docs, "Trusted publishing for npm packages"](https://docs.npmjs.com/trusted-publishers), updated 2026: publishing from CI without a stored token, supported runners, and automatic provenance
- [npm Docs, "Generating provenance statements"](https://docs.npmjs.com/generating-provenance-statements), updated 2026: what provenance proves and what it doesn't
- [Supernova, "8 Examples of Versioning in Leading Design Systems"](https://www.supernova.io/blog/8-examples-of-versioning-in-leading-design-systems), 2024
- [Nathan Curtis, "Versioning Design Systems"](https://medium.com/eightshapes-llc/versioning-design-systems-48cceb5ace4d), 2018: versioned doc URLs (Morningstar)
- [Nathan Curtis, "Design System Release Cadence"](https://medium.com/eightshapes-llc/design-system-release-cadence-2e3e6694ba21), 2018: two to four hours per release at Salesforce Lightning and Morningstar
- [Changesets, "Fixed Packages"](https://github.com/changesets/changesets/blob/main/docs/guide/fixed-packages.md), living doc: one version for a group
- [Changesets, "Linked Packages"](https://github.com/changesets/changesets/blob/main/docs/guide/linked-packages.md), living doc: a shared number, bumped only on change
- [Changesets, "Configuration File"](https://github.com/changesets/changesets/blob/main/docs/guide/config.md), living doc: `updateInternalDependencies` and the linked-versus-fixed warning
- [zeroheight, "Deprecating in design systems: When it's time to say goodbye"](https://help.zeroheight.com/hc/en-us/articles/36474257606555-Deprecating-in-design-systems-When-it-s-time-to-say-goodbye), n.d.: build tooling that warns or fails on deprecated use

## Figma library releases

- [Nathan Curtis, "Figma Shared Libraries"](https://nathanacurtis.substack.com/p/figma-shared-libraries-d2dfbf9d1b8d), 2022: maintainers on main, contributors on branches
- [Figma Learn, "Guide to branching"](https://help.figma.com/hc/en-us/articles/360063144053), living doc: publishing only from the main file, review options, and plan availability
- [Figma, "Branching in Figma"](https://www.figma.com/best-practices/branching-in-figma/), n.d.: branches as pull requests for non-editors
- [Figma Learn, "Publish a library"](https://help.figma.com/hc/en-us/articles/360025508373), living doc: the publish description and where subscribers see it
- [Figma Learn, "Review and accept library updates"](https://help.figma.com/hc/en-us/articles/360039234193), living doc: the update badge, Update and Update all, and comparison views
- [GitLab Pajamas, "Release process"](https://design.gitlab.com/get-started/uik-release-process), updated 2026: milestone releases, the four note categories, present-tense entries, a second designer's review, and publishing tokens first
- [GitLab Pajamas, "Breaking changes"](https://design.gitlab.com/get-started/uik-breaking-changes), updated 2026: the breaking-change definition, four impact levels, the configuration matrix, and deprecation marking
- [GitLab Pajamas, "Release notes"](https://design.gitlab.com/get-started/uik-release-notes), updated 2026: breaking entries labelled by impact level

## Dependency observability

- [Murphy Trueman, "We know how to build design systems, but we don't know how to operate them"](https://blog.murphytrueman.com/we-know-how-to-build-design-systems-but-we-dont-know-how-to-operate-them/), 2026
- Spotify Encore — daily version-usage statistics and slot/prop-override analytics, referenced via [Murphy Trueman](https://blog.murphytrueman.com/we-know-how-to-build-design-systems-but-we-dont-know-how-to-operate-them/) (2026) and [Figma, "How Spotify's design system goes beyond platforms"](https://www.figma.com/blog/creating-coherence-how-spotifys-design-system-goes-beyond-platforms/) (2023)
- [Dependency-Track documentation](https://docs.dependencytrack.org/), living doc — SBOM-based component analysis, the supply-chain-security analogue of this practice

## Case Studies

- [Ness Grixti, "Wise Multi-Brand Design System — Case Study"](https://nessgrixti.com/portfolio/wise-multi-brand/), n.d.
- zeroheight, *Design Systems Report 2026*
- Figma / Design Executive Council — Grammarly champions-network anecdote, via "The new business case for design systems" (2026)
- [Chris Ballantine-Thomas, "Iterating the GOV.UK Design System contribution model"](https://designnotes.blog.gov.uk/2023/05/31/iterating-the-gov-uk-design-system-contribution-model/), 2023
- [GOV.UK Design System, GitHub Discussions](https://github.com/alphagov/govuk-design-system/discussions), living doc: the community backlog category, which replaced the backlog repo in October 2026

## Long-term Scale

- [Kathrin Schalber, "UXT to Siemens Industrial Experience Migration"](https://ix.siemens.io/blog/2025/09/31/uxt-eos), Siemens iX blog, October 2025
- [Siemens iX documentation](https://ix.siemens.io/docs/home/overview) and [Siemens iX on GitHub](https://github.com/siemens/ix), living docs — open-source, multi-framework (React, Angular, Vue, Blazor) design system
- David Sward, "Solving the Design System Problem When Products Live for Decades," UXDX EMEA 2026 — cited from the published session description; no public transcript or recording was available at time of writing, so claims drawn from it are flagged inline as his framing rather than independently verified

## System Takeover

- [Murphy Trueman, "Design system archaeology"](https://blog.murphytrueman.com/design-system-archaeology/), April 2026
- [Nathan Curtis, "Adopting Design System Generations"](https://nathanacurtis.substack.com/p/adopting-design-system-generations-900535442a16), 2024
- Amy Hupe, "Renovating a design system: Why modernization should feel like turning dials, not flipping switches," zeroheight blog, June 2026 — cited from title/framing only; the post's body text was not retrievable at time of writing

## Communication

- [Nathan Curtis, "Design System Communications"](https://medium.com/eightshapes-llc/design-system-communications-ca679ffc36d3), 2019
- [Nathan Curtis, "Design System Release Cadence"](https://medium.com/eightshapes-llc/design-system-release-cadence-2e3e6694ba21), 2018
- [Nathan Curtis, "Stewarding Design System Contributions"](https://medium.com/eightshapes-llc/stewarding-design-system-contributions-817665b6c7dd), 2020
- [Twilio Paste, GitHub Discussions: Office Hours](https://github.com/twilio-labs/paste/discussions/categories/office-hours), living doc
- [GOV.UK Design System, "A guide to the design system monthly chat"](https://team-playbook.design-system.service.gov.uk/community/a-guide-to-the-design-system-monthly-chat), living doc
- [Acorn Design System (Mozilla), "Office hours"](https://acorn.firefox.com/latest/support/help-and-support/office-hours-UePgrNIe), living doc
- Brad Frost, *Atomic Design* (2016), Chapter 5 — office hours, state-of-the-union meetings, the Shyp/Micah Sivitz PR-notification example
- [Figma / Design Executive Council, "The Future of Design Systems is Marketing"](https://www.figma.com/blog/the-future-of-design-systems-is-marketing/), 2024 — Spotify, News UK examples
- [Catriona Shedd, "Design Systems Ambassador at Salesforce"](http://www.catrionashedd.com/portfolio/design-systems-ambassador-at-salesforce/), n.d.
- [Omlet, "Scaling adoption and advocacy for an enterprise-wide design system with Guy Segal"](https://omlet.dev/blog/scaling-design-system-adoption-and-advocacy-with-guy-segal/), 2024 — Thomson Reuters ambassador pods
- zeroheight, *Design Systems Report 2026* — staffing data
- [Design System Tactics, "Office Hours"](https://www.designsystemtactics.com/tactics/office-hours), n.d.: how-to link for the term
- [Design System Tactics, "System Champions and Advocates"](https://www.designsystemtactics.com/tactics/system-champions-and-advocates), n.d.: how-to link for the term

## Adoption Metrics

- [Murphy Trueman, "The component adoption gap: understanding the psychology behind design system success"](https://murphytrueman.substack.com/p/the-component-adoption-gap-understanding), 2025
- zeroheight, *Design Systems Report 2026*
- David Vera / zeroheight help centre, "How to measure the dev side of a design system," n.d. — Pinterest FigStats, Atlassian's adoption scanner
- [Productboard, "How we measure adoption of a design system at Productboard"](https://www.productboard.com/blog/how-we-measure-adoption-of-a-design-system-at-productboard/), 2021
- [Mews Developers, "Building a design system adoption metric from production data"](https://developers.mews.com/design-system-adoption-metric-building/), 2025
- [Ness Grixti, "The Hidden Work Behind Design System Adoption"](https://nessgrixti.com/articles/the-hidden-work-behind-design-system-adoption/), 2025
- [Ben Callahan, "Design System Micro-Adoption"](https://bencallahan.com/design-system-micro-adoption), 2024: poll of 27 practitioners from *The Question*
- [Ben Callahan, "Design System Deviation is a Signal"](https://bencallahan.com/design-system-deviation-is-a-signal), 2025: poll of 57 practitioners and the Honeycomb example

## Documentation coverage

- zeroheight, *Design Systems Report 2026*
- [Ness Grixti, "The Hidden Work Behind Design System Adoption"](https://nessgrixti.com/articles/the-hidden-work-behind-design-system-adoption/), 2025
- [Ness Grixti, "Wise Design System Onboarding"](https://nessgrixti.com/portfolio/wise-design-onboarding/), n.d.

## Communicating value, estimating ROI & business alignment

- zeroheight, *Design Systems Report 2026*
- [Figma / Design Executive Council, "The new business case for design systems"](https://www.figma.com/blog/the-new-business-case-for-design-systems/), 2026 — Freshworks, SAP, Hyundai Motor Group, Grammarly, Linear, Notion examples
- [Supernova, "Getting Executive Buy-In and Proving ROI of Design Systems"](https://www.supernova.io/blog/getting-executive-buy-in-proving-roi-design-systems), 2024 — interviews with Lauren LoPrete (Cash App) and PJ Onori (Instacart)
- [Supernova, "How to Build a Business Case for Your Design System"](https://www.supernova.io/blog/how-to-build-a-business-case-for-your-design-system), 2024
- [Mike Fortuna, "How I Calculated the Business Case for a Design System"](https://medium.com/@m4tuna/how-i-calculated-the-business-case-for-a-design-system-549def283eb5), 2024: the per-component cost formula and button example
- [Design System Tactics, "Business Case"](https://www.designsystemtactics.com/tactics/business-case), n.d.: how-to link for the term
- [Adobe XD, "20 levers for communicating the value/ROI of design"](https://xd.adobe.com/ideas/perspectives/leadership-insights/20-levers-communicating-value-roi-design), 2020
- Murphy Trueman, `design-system-ops` — [`knowledge-notes/executive-communication.md`](https://github.com/murphytrueman/design-system-ops/blob/main/knowledge-notes/executive-communication.md), living doc: labelled figures, one loaded rate, and payback from running totals; growth, risk, and cost framing, phased asks, and following a proposal to a decision
- Nathan Curtis, quoted in Brad Frost, *Atomic Design* (2016), Chapter 5 — "a living, funded product with a roadmap & backlog"

## Brand alignment

- [userQ, "Design Systems vs. Brand Guidelines"](https://userq.com/design-systems-vs-brand-guidelines-understanding-the-key-differences/), 2025
- [Ness Grixti, "Wise Multi-Brand Design System — Case Study"](https://nessgrixti.com/portfolio/wise-multi-brand/), n.d. — also cited in [Case Studies](/ds101/case-studies/)
- [GOV.UK Frontend, "Release v5.10.0"](https://github.com/alphagov/govuk-frontend/releases/tag/v5.10.0), 2025: the opt-in brand refresh, setup-specific instructions, the 25 June 2025 go-live date, and the assets teams updated by hand
- [GOV.UK Frontend, "Release v6.0.0"](https://github.com/alphagov/govuk-frontend/releases/tag/v6.0.0), 2026: the refreshed brand as default, and the old brand and `rebrand` flags removed
- [GOV.UK Frontend, "Staying up to date with changes"](https://frontend.design-system.service.gov.uk/staying-up-to-date/), living doc: teams responsible for checking their service after upgrading
- [Design System Tactics, "Migration Guides"](https://www.designsystemtactics.com/tactics/migration-guides), n.d.: how-to link for the term
- [Vishal Kapoor and Kishan Koriya, "Config London 2025: The Future of Digital-First Rebrand"](https://www.youtube.com/watch?v=ZHN0SkrzxdY), Figma, 2025: Lloyds' design language layer between brand and the design system, testing the new theme behind feature flags with 8,000+ beta users, and replacing PDF assets with SVGs inside a rule-based canvas
- [DHL Brand Hub](https://www.dpdhl-brands.com/en/group/), living doc; [MetaDesign — DHL](https://metadesign.com/en/work/dhl), 2019 — brand-management platform, cited as a boundary example rather than a design-system case study

## Stakeholder alignment & planning horizons

- [Marianne Ashton-Booth, "From Silos to Systems"](https://marianneashtonbooth.com) — UXDX Berlin 2026 talk; ITVX Mosaic design system case study, stakeholder influence/frequency quadrant, Now/Next/Future planning horizons, LeanDS framework
- [Marianne Ashton-Booth, "LeanDS Framework"](https://marianneab.substack.com/p/leands-framework), 2024 — `marianneab.substack.com`
- Stafford Beer, *Diagnosing the System for Organisations* (1985) — the Viable System Model, applied to design systems by Ashton-Booth
- Simon Sinek's Golden Circle (Why/How/What), from *Start With Why* (2009), applied to stakeholder levels by Ashton-Booth
- zeroheight, *Design Systems Report 2026*

## AI readiness, governance under AI consumption, Agentic Workflows, AI output discipline, scaling AI effort

- [Romina Kavcic, "Design tokens that AI can actually read"](https://learn.thedesignsystem.guide/p/design-tokens-that-ai-can-actually), 2025
- [Cris Morales, "What Does AI-Readiness Mean in Design Systems?"](https://southleft.com/insights/design-systems/what-does-ai-readiness-mean-in-design-systems/), 2026 — Southleft: repository vs. consumption readiness, the Astryx comparison
- [Romina Kavcic, "Should you build an agent for your design system"](https://learn.thedesignsystem.guide/p/should-you-build-an-agent-for-your), 2026
- [Murphy Trueman, "Your next design system user is an agent"](https://blog.murphytrueman.com/your-next-design-system-user/), 2025
- [Murphy Trueman, "Your design system is fragmenting into agent files"](https://blog.murphytrueman.com/your-design-system-is-fragmenting-into-agent-files/), 2026: the Storybook Component Manifest and its MCP add-on
- Murphy Trueman, `design-system-ops` — `knowledge-notes/ai-readiness.md`, `agent-orchestration-guide.md`, `output-discipline.md`, `mcp-setup-guide.md`. Living doc. In September 2026 the MCP guide's middle layer changed from a system MCP server to repo files with an `AGENTS.md` entry point.
- [Romina Kavcic, "5 MCP Connections Every Design System Team Needs Right Now"](https://learn.thedesignsystem.guide/p/5-mcp-connections-every-design-system), 2025
- [Shane P Williams, "Legibility Is the New Governance"](https://designsystemscollective.substack.com/p/legibility-is-the-new-governance), 2026 — Design Systems Collective
- [Shane P Williams, "The Informal Contract Is Over"](https://designsystemscollective.substack.com/p/the-informal-contract-is-over), 2026 — Design Systems Collective
- [Shane P Williams, "Drift Doesn't Announce Itself"](https://designsystemscollective.substack.com/p/drift-doesnt-announce-itself), 2026 — Design Systems Collective
- [Shane P Williams, "The Job Nobody Is Hiring For Yet"](https://designsystemscollective.substack.com/p/the-job-nobody-is-hiring-for-yet), 2026 — Design Systems Collective
- [Atlassian, "The AI PDLC Playbook"](https://atlassianblog.wpengine.com/wp-content/uploads/2026/11/ai-pdlc-playbook.pdf), 2026: decision boundaries and the security-fix example

## Agent CI Pipelines

- [GitHub, "Safe Outputs"](https://github.github.com/gh-aw/reference/safe-outputs/), living doc — GitHub Agentic Workflows documentation
- [Sil Bormüller, "Your Design System Is Not Ready for AI Agents"](https://www.intodesignsystems.com/blog/design-system-not-ready-for-ai-agents), 2026 — conference write-up carrying the auto-merge / draft PR / suggest-only trust tiers (not attributed to a speaker), Romina Kavcic's "level three" quote, Jan Six's GitHub Primer safe-outputs example, and Diana Wolosin's Indeed pipeline figures, from the AI Design Systems Conference 2026
- Murphy Trueman, `design-system-ops` — `knowledge-notes/ai-readiness.md`. Living doc.

## Agent Evals

- [Murphy Trueman, "Design systems need evals"](https://blog.murphytrueman.com/design-systems-need-evals/), 2026: mechanical vs. judgment checks, intent-level prompts, the promptfoo example, regression suites in CI
- [Cris Morales, "What Does AI-Readiness Mean in Design Systems?"](https://southleft.com/insights/design-systems/what-does-ai-readiness-mean-in-design-systems/), 2026 — Southleft: bare runs beating agent files, ghost tokens, the `AGENTS.md` refactor figures, the password-field judgment failure
- [Cris Morales, "The autonomy vs alignment dial for AI"](https://southleft.com/insights/design-systems/the-autonomy-vs-alignment-dial-for-ai/), 2026 — Southleft: extended briefs, the visual re-grading pass, the 19-reviewer blind panel, the output-to-rule loop
- [Christoph Hellmuth, Open Design System Bench](https://github.com/christophhdesign/open-design-system-bench), living doc: context levels, scoring dimensions and weights, the screenshot gallery, run profiles and CI gates. v1.3 (October 2026) made bare runs fully bare, so earlier baselines aren't directly comparable.
- [Vercel, "How our agents build on-brand pages with design.md"](https://vercel.com/blog/how-our-agents-build-on-brand-pages-with-design-md), 2026: frozen eval scenarios, blind A/B review, routing corrections to prose, stylesheet, or check, the 39 vs. 91 failure count
- [Sudharsanam Narasimhan, Kylor Hall and Michael Abrahamian, "Giving AI agents design system context from the terminal: what we learned building a CLI"](https://www.atlassian.com/blog/ai-at-work/giving-ai-agents-design-system-context-from-the-terminal-what-we-learned-building-a-cli), Atlassian, 2026: transcripts showing agents reading source files instead of instructions

## Context engineering, documentation for agents, agentic UI patterns, generative loops

- [Cris Morales, "What Does AI-Readiness Mean in Design Systems?"](https://southleft.com/insights/design-systems/what-does-ai-readiness-mean-in-design-systems/), 2026 — Southleft: hardcoded lists in agent files, ghost tokens, "one truth in one place," the `AGENTS.md` refactor, principles over answer lists, the password-field missing slot
- [Cris Morales, "The autonomy vs alignment dial for AI"](https://southleft.com/insights/design-systems/the-autonomy-vs-alignment-dial-for-ai/), 2026 — Southleft: "Agents consume files as truths," recipes vs. principles, "naming creates consistency and silence creates variety"
- [Vercel, "How our agents build on-brand pages with design.md"](https://vercel.com/blog/how-our-agents-build-on-brand-pages-with-design-md), 2026: a public guidance file for agents outside the codebase, named anti-patterns, observable rules
- [Vercel, `design.md`](https://vercel.com/design.md), living doc
- [Diana Wolosin, "Design Systems for AI: Introducing the Context Engine"](https://www.designsystemscollective.com/design-systems-for-ai-introducing-the-context-engine-777726da6a01), n.d.
- Murphy Trueman, `design-system-ops`, [`skills/metadata-schema-generator/SKILL.md`](https://github.com/murphytrueman/design-system-ops/blob/main/skills/metadata-schema-generator/SKILL.md), living doc: per-value `semantic` guidance in component metadata
- Murphy Trueman, `design-system-ops`, [`knowledge-notes/ai-readiness.md`](https://github.com/murphytrueman/design-system-ops/blob/main/knowledge-notes/ai-readiness.md), living doc: selecting a component "over alternatives," specific anti-patterns
- Murphy Trueman, `design-system-ops`, [`knowledge-notes/component-bestiary-reference.md`](https://github.com/murphytrueman/design-system-ops/blob/main/knowledge-notes/component-bestiary-reference.md), living doc: anti-pattern depth scaled by a component's risk
- [Cristian Morales, "Design system documentation as structured metadata"](https://www.giorris.dev/thoughts/design-system-documentation-as-structured-metadata), 2026: anti-patterns as scenario, reason, alternative; `aiHints.selectionCriteria`; metadata taken from existing docs
- [Nathan Curtis, "Component Design Guidelines"](https://nathanacurtis.substack.com/p/component-design-guidelines-eca706100e7c), 2018 `Dated` — written for human-read guideline pages, before agents read design system docs; cited only for the "Use when" / "Don't use when" pair and the "Instead, use" redirect
- [Romina Kavcic, "Design tokens that AI can actually read"](https://learn.thedesignsystem.guide/p/design-tokens-that-ai-can-actually), 2025: the token `meta` example
- Diana Wolosin — benchmark of 8 MCP configurations against 1,056 prompts at Indeed, referenced via [Into Design Systems conference](https://www.intodesignsystems.com/), 2026
- [Jan Six, Into Design Systems conference, "Build design systems with agents"](https://www.intodesignsystems.com/agenda/build-design-systems-with-agents), 2026
- [Carbon Design System, "Carbon for AI"](https://carbondesignsystem.com/guidelines/carbon-for-ai/), living doc
- [AWS Cloudscape, "User-authorized actions"](https://cloudscape.design/gen-ai/patterns/user-authorized-actions/), living doc
- [AWS Cloudscape, "Response regeneration"](https://cloudscape.design/gen-ai/patterns/response-regeneration/), living doc
- [GitLab Pajamas, "AI-human interaction"](https://design.gitlab.com/patterns/ai-human-interaction/), living doc — patterns explicitly flagged by GitLab as still in development
- [Atlassian, "Atlassian Design System: building the context engine for the AI era"](https://www.atlassian.com/blog/ai-at-work/atlassian-design-system-building-the-context-engine-for-the-ai-era), 2026
- [Microsoft Learn, "Human-centered design for agents"](https://learn.microsoft.com/en-us/agents/design-guidelines/human-centered-design), living doc — flagged on the source page as AI-generated content on an official Microsoft doc, not an individually authored piece
- [Sudharsanam Narasimhan, Kylor Hall and Michael Abrahamian, "Giving AI agents design system context from the terminal: what we learned building a CLI"](https://www.atlassian.com/blog/ai-at-work/giving-ai-agents-design-system-context-from-the-terminal-what-we-learned-building-a-cli), Atlassian, 2026: one dataset served through a skill, MCP server and CLI, the CLI vs. MCP benchmark, and reading transcripts

## Figma Agent Access

- [Nathan Curtis, "Figma Specifications on Command"](https://nathanacurtis.substack.com/p/figma-component-specs-on-command), 2026: MCP vs. mechanical extraction, the button and action list compression figures, AI downstream of specs
- [Directed Edges, `specs`](https://github.com/DirectedEdges/specs), living doc: `specs-cli` setup, personal access token, and licensing
- [Sil Bormüller, `figma-cli` README](https://github.com/silships/figma-cli/blob/main/README.md), living doc: connection modes, the self-measured token comparison with API-based MCP, the `snapshot`/`check` commands, and reuse handles with `instantiate`
- [Sil Bormüller, `figma-cli` `roundtrip.js`](https://github.com/silships/figma-cli/blob/main/src/lib/roundtrip.js), living doc: the "renders white" failure and the token-layer comparison behind `check --roundtrip`
- [Nathan Curtis, "What Specifications Leave Behind"](https://nathanacurtis.substack.com/p/what-component-specs-leave-behind), 2026: rendering specs back into Figma, the hex-for-token loss, and what specs can't carry yet
- [Sil Bormüller, `figma-cli` SECURITY.md](https://github.com/silships/figma-cli/blob/main/SECURITY.md), living doc: what each connection mode touches

## Authoring Harness

- [Nathan Curtis, "A Spec-first Component Authoring Harness"](https://nathanacurtis.substack.com/p/a-spec-first-component-authoring), 2026: the seven harness parts, the token and timing figures from his sessions, reference packs, analysis reports, and cross-file validation
- [Sudharsanam Narasimhan, Kylor Hall and Michael Abrahamian, "Giving AI agents design system context from the terminal: what we learned building a CLI"](https://www.atlassian.com/blog/ai-at-work/giving-ai-agents-design-system-context-from-the-terminal-what-we-learned-building-a-cli), Atlassian, 2026: agents reading source files instead of instructions

## AI Prototyping

- [Guy Jenkins, "Building Protobox: Our Home-Grown AI Prototyping Tool"](https://www.linkedin.com/pulse/building-protobox-our-home-grown-ai-prototyping-tool-guy-jenkins-gsw7c/), Atlassian, 2026: Protobox, the failure list, Pre-flight and Spec-gen, and code in the convergence phase
- [Atlassian, "The AI PDLC Playbook"](https://atlassianblog.wpengine.com/wp-content/uploads/2026/11/ai-pdlc-playbook.pdf), 2026: what the prototype spec contains, the estimated design-to-build figure, and Ship to Prod
- [Atlassian Design System, llms-full.txt](https://atlassian.design/llms-full.txt), living doc: the instruction to use only listed tokens
- [Ben Callahan, "Where AI is failing design systems, and where we are failing AI"](https://bencallahan.com/where-ai-is-failing-design-systems), 2025: survey of 95 practitioners on where AI earns and loses trust

## Tooling

Vendor docs and pricing pages, used only for plan, seat, and license details.

- [Figma Learn, "Code Connect"](https://help.figma.com/hc/en-us/articles/23920389749655-Code-Connect), living doc: Organization and Enterprise plans, Full or Dev seat
- [Figma Learn, "Guide to the Figma MCP server"](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server), living doc: remote vs. desktop server availability
- [Figma Learn, "Claude Code and Figma: Set up the MCP server"](https://help.figma.com/hc/en-us/articles/39888612464151-Claude-Code-and-Figma-Set-up-the-MCP-server), living doc: the Figma plugin for Claude Code
- [Figma Learn, "Figma skills for MCP"](https://help.figma.com/hc/en-us/articles/39166810751895-Figma-skills-for-MCP), living doc: the skill list, and the Organization or Enterprise requirement for `figma-code-connect`
- [Figma Developer Docs, "Write to canvas"](https://developers.figma.com/docs/figma-mcp-server/write-to-canvas/), living doc: Full seat to write, Dev seat read-only
- [Figma, "Agents, Meet the Figma Canvas"](https://www.figma.com/blog/the-figma-canvas-is-now-open-to-agents/), 2026: free during beta, usage-based later
- [Figma Developer Docs, "Rate limits & access" (MCP server)](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/), living doc
- [Figma Developer Docs, "Rate limits" (REST API)](https://developers.figma.com/docs/rest-api/rate-limits/), living doc: Starter plan file-read limits
- [Figma Developer Docs, "Variables"](https://developers.figma.com/docs/rest-api/variables/), living doc: Enterprise only
- [Figma Developer Docs, "Library Analytics"](https://developers.figma.com/docs/rest-api/library-analytics-intro/), living doc: Enterprise only
- [Figma Learn, "View and explore library analytics"](https://help.figma.com/hc/en-us/articles/360039238353-View-and-explore-library-analytics), living doc: Organization and Enterprise plans
- [Tokens Studio documentation](https://docs.tokens.studio/), living doc: Pro-only features
- [Specs plugin documentation](https://www.specsplugin.com/), living doc: Pro features
- [Style Dictionary](https://styledictionary.com/), living doc
- [Terrazzo](https://terrazzo.app/), living doc: MIT license
- [Storybook, "Manifests"](https://storybook.js.org/docs/ai/manifests), living doc: AI features in preview
- [GitHub Agentic Workflows](https://github.github.com/gh-aw/), living doc: supported engines and billing
- [Claude Code, "Advanced setup"](https://code.claude.com/docs/en/setup), living doc: required plans
- [Chromatic pricing](https://www.chromatic.com/pricing), living doc: free plan snapshot allowance, paid plan prices
- [Changesets](https://github.com/changesets/changesets), living doc: MIT license
- [Airtable pricing](https://airtable.com/pricing), living doc
- [PostHog pricing](https://posthog.com/pricing), living doc

## A note on sourcing discipline

Every claim on this site is attributed to a specific person, post, report, or named
company outcome — not to "the industry" or an unnamed consensus. Where two sources agree
independently, that's noted as two people reaching the same conclusion separately, not
merged into one voice. Where they disagree, both positions are left standing. If a page
needed a claim none of its sources actually support, it says so as an open question
rather than inventing an answer. See [Start here](/ds101/) for the full framing.
