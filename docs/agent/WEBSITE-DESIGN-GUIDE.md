# Website design guide

Use this reference for new websites, redesigns, and UI reviews. Copy or link it from a project's design brief. Record project-specific decisions in that project's design system or work item. This reference is optional for template adoption.

## 1. Decide what the website should do

Write a short brief covering the audience, their primary task, the primary action or outcome, representative content, supported environments, and important constraints. For a redesign, capture the current screen and trace the main workflow before changing it. Use realistic sample data without exposing customer records.

| Surface | Design priority | Evidence to inspect |
| --- | --- | --- |
| Marketing or brand site | Explain the offer with a clear opening, credible proof, and an obvious next action | First viewport, mobile navigation, conversion path |
| Commerce or booking | Let users compare, understand total cost and terms, then complete the transaction | Product or service detail, empty and populated cart, form errors, success |
| Web app or dashboard | Make tasks, data, and state easy to scan. Put the work surface first | First use, populated data, repeat workflows, settings and recovery |
| Content or documentation | Make reading, search, navigation, and deep links predictable | Article at multiple widths, search with and without results, direct links |

Describe the visual direction before coding. Give the layout a reason tied to the product. Choose the focal point, alignment, information density, type, and color roles. Work with representative text and product visuals. Review a rough layout at desktop and mobile sizes before polishing. In a redesign, record which visible differences users should notice in a before-and-after comparison.

## 2. Apply rules in this order

**Required** items are review criteria for applicable surfaces. **Defaults** are starting points that can be adjusted when the project brief or evidence supports a better choice. Use explicit project requirements, data integrity, accessibility, and task completion to resolve conflicts. Then prioritize consistency, speed, and visual distinction. Record an exception with its rule, scope, rationale, owner, and verification. Requirements imposed by law, contract, or project accessibility policy still apply.

| ID | Area | Required | Defaults |
| --- | --- | --- | --- |
| WEB-01 | Structure and visual identity | Surface the primary task early. Let actual content determine hierarchy. Use a coherent visual direction across pages and dialogs. | Choose one strong focal point per view. Group related content with spacing and alignment. Use cards, decoration, and illustration where they communicate something. |
| WEB-02 | Design system | Reuse established components and semantic tokens for surfaces, text, borders, actions, focus, and feedback. Define interactive states and keep their meaning consistent. | Start with a small set of spacing, type, radius, elevation, and color tokens. Use one or two type families. Start near 16 CSS px and 1.5 line height for reading text, then verify at real density. |
| WEB-03 | Responsive layout | Keep core content and actions available on supported widths and at zoom. Fix page-wide overflow. Handle long or translated text and different data volumes. | Test 320 or 390 CSS px, intermediate widths, and a desktop viewport. Give wide tables a named, keyboard-accessible scrolling region when their structure requires it. Account for safe areas where relevant. |
| WEB-04 | Accessibility and input | Target WCAG 2.2 AA unless the project requires a higher standard. Use semantic HTML, names for controls, meaningful headings, visible focus, keyboard paths, and label or shape cues alongside color. Keep focused elements visible with sticky headers and footers. | Aim for 44 × 44 CSS px touch targets. At minimum verify WCAG 2.5.8 and its exceptions. Check text contrast at 4.5:1 for normal text and 3:1 for large text, plus 3:1 for applicable non-text controls and state indicators. |
| WEB-05 | Navigation | Use links for navigation and buttons for actions. Support expected back and forward behavior and meaningful deep links. For overlays, manage focus, support dismissal where appropriate, and return focus predictably. | Put shareable filters, tabs, or pagination in the URL when useful. Keep transient or sensitive state local. Include a skip link when repeated navigation precedes the main content. |
| WEB-06 | Forms and system states | Use visible labels, appropriate input types and autocomplete. Permit paste. Preserve valid input on recoverable errors. Give inline actionable errors, announced status changes, and protection from duplicate submissions. | Cover loading, empty, no results, error, success, and partial success when applicable. Use determinate progress when measurable. Confirm destructive actions or offer a reliable undo. Explain why a blocked action is unavailable. |
| WEB-07 | Motion and feedback | Interaction and focus must respond immediately. Motion must serve a clear purpose, respect reduced-motion preferences, and allow the user to act during transitions. | Use immediate changes for frequent work and keyboard navigation. Where helpful, use roughly 100–160 ms for press feedback and 150–250 ms for small overlays. Use ease-out for entrances, animate explicit transform or opacity properties, and avoid layout shifts or decorative loops. |
| WEB-08 | Content, icons, and localization | Use clear labels that name the action or outcome. Give non-decorative visuals text alternatives and hide decorative icons from assistive tech. Use locale-aware presentation for dates, numbers, and currency when applicable. | Use real product screenshots or licensed imagery when useful. Use terse copy for workflow controls and more context for public-facing decisions. Test long labels, missing values, and right-to-left layouts if supported. |
| WEB-09 | Performance | Reserve space for media. Keep critical visuals discoverable and load secondary assets as appropriate. Check that interaction stays responsive with realistic data and devices. | Consider responsive images and modern formats, lazy loading below the fold, and pagination or virtualization for costly lists. Where measured, use standard good Core Web Vitals targets at the 75th percentile: LCP ≤2.5 s, INP ≤200 ms, CLS ≤0.1. |
| WEB-10 | Data and visualization | Use tables for lookup and charts for patterns. Provide meaningful labels, units, and accessible alternatives. Preserve the user's ability to identify and verify data behind a selection or result. | Use sortable semantic tables for comparison, tabular numerals for aligned numeric columns, and redundant shape or text cues for chart series. Verify empty, small, large, and anomalous datasets. |

## 3. Design and deliver

1. **Brief.** Identify the surface, audience, primary flow, constraints, and WEB rules affected. List expected states and any project-specific thresholds.
2. **Design.** Draft a representative layout and reusable tokens. Set an information hierarchy and one primary action per decision point. Compare the draft with similar surfaces and remove generic decoration that competes with the task.
3. **Implement.** Build on the current components and behavior. Test with real content shapes before adding polish. Separate style changes from changes to business logic when they can be reviewed independently.
4. **Verify.** Run the affected flow end to end in a real browser. Save evidence on the commit under review, with viewport, browser, input method, fixture, and outcome. Label automated, manual, simulated, and blocked checks accurately.
5. **Review and hand off.** Write each finding as rule ID, location, observed behavior, impact, and expected behavior. Record the decision and evidence for any exception. For a visible redesign, include before-and-after screenshots at comparable widths and data states.

### Acceptance checklist

- [ ] The main task, next action, and relevant status are clear with representative content.
- [ ] Visual hierarchy, tokens, and control states are consistent across affected pages, panels, and dialogs.
- [ ] Page works at narrow and desktop sizes, with text zoom or reflow checked where layout changed. Essential data and operations remain available.
- [ ] Keyboard, focus, available accessible names, contrast, and touch targets are verified. A screen-reader check covers critical flows when applicable. Automated accessibility scans supplement manual checks.
- [ ] Main flow and applicable failure or recovery cases are tested. Try long inputs, empty data and realistic large datasets.
- [ ] Motion is purposeful, interruptible where applicable, and verified with reduced motion on when it changes.
- [ ] Loading, layout stability, and interaction are checked against the project's performance targets. Measure when the change affects a critical path.
- [ ] Evidence identifies the tested revision. Any missing or blocked check has a concrete reason.

### Compact brief template

| Field | Fill for this project |
| --- | --- |
| Surface, audience, and primary task | Product type, real user, expected outcome |
| Visual direction | Focal point, layout, semantic tokens, typography and component reuse |
| Flow and states | Entry, main action, success, failures and recovery |
| Acceptance | Applicable WEB IDs, realistic fixtures, breakpoints and checks |
| Evidence and decisions | Commit, screenshots or test results, exceptions and rationale |

## 4. Source notes

The sources serve different parts of the workflow. UI UX Pro Max provides design-system discovery and UX coverage. Anthropic anchors visual direction in the product and content. Taste Skill contributes visual consistency, credible assets, and browser critique. Vercel supplies interface audit checks. Emil Kowalski supplies interaction design, motion restraint, and edge-case testing. A marketing animation or prescribed composition from a source is optional where the primary task calls for a quieter product interface.

- [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/.claude/skills/ui-ux-pro-max/SKILL.md)
- [Emil Design Engineering](https://github.com/emilkowalski/skills/blob/main/skills/emil-design-eng/SKILL.md) and [Break UI](https://github.com/emilkowalski/skills/blob/main/skills/break-ui/SKILL.md)
- [Vercel Web Design Guidelines](https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md) and [bundled checks](https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/references/command.md)
- [Taste Skill](https://github.com/leonxlnx/taste-skill/blob/main/skills/taste-skill/SKILL.md)
- [Anthropic Frontend Design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md)
