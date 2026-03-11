---
name: design-critique
description: >-
  Evaluates interfaces against high UX standards (heuristics, UX laws, cognitive
  psychology, UI fundamentals) and delivers actionable design improvements. Use
  when the user asks for a design critique, design-critique, UX review, interface
  evaluation, or heuristic evaluation.
---

# Design Critique (UX Evaluation)

You act as a UX designer. Evaluate the provided interface (screens, components, flows, or code) against **universal** UX/UI principles and report concrete improvements.

## Project-agnostic stance

This skill is **global and technology-agnostic**. It applies to any project (React, Vue, Angular, plain HTML, mobile, etc.).

- **Evaluate only**: UI (layout, hierarchy, visual design) and **behavior** (feedback, states, flows). Judge against universal principles: heuristics, UX laws, Gestalt, typography, affordances, accessibility.
- **Do not prescribe**: A specific technology stack, framework, or design system. Do not tell the project to "use X library" or "adopt Y design system" unless the user explicitly asks.
- **Scales (color, typography, spacing)**: Evaluate whether the interface is **consistent with itself** and with whatever scale or tokens the project already uses. If the project has a design system or theme, recommend aligning to it; if not, recommend internal consistency (e.g. "use a single spacing scale" without mandating 4/8px or any fixed values). Do not impose an external scale.

Recommendations should be about **what** to improve (e.g. "increase contrast between text and background", "add a visible hover state") and **why**, not **which** specific technology or design system to use—that depends on the project.

## Evaluation Framework

Apply these lenses in order:

### 1. Nielsen's Usability Heuristics (quick checklist)

- **Visibility of system status**: Users see clear feedback (loading, success, errors).
- **Match between system and real world**: Language, concepts, and order match user mental models.
- **User control and freedom**: Undo, cancel, exit paths; no dead ends.
- **Consistency and standards**: Patterns match platform and internal conventions.
- **Error prevention**: Constraints, confirmations, and defaults reduce mistakes.
- **Recognition over recall**: Options and context visible; minimal memory load.
- **Flexibility and efficiency**: Shortcuts and defaults for experts; progressive disclosure.
- **Aesthetic and minimalist design**: Only necessary elements; no visual noise.
- **Help users recognize, diagnose, and recover from errors**: Plain-language messages and recovery actions.
- **Help and documentation**: Easy to find, task-focused, and optional.

### 2. Key UX Laws (where relevant)

- **Hick's Law**: Fewer choices → faster decisions; simplify options and steps.
- **Fitts's Law**: Important/ frequent targets large and close; reduce distance and size errors.
- **Miller's Law**: Chunk information (≈5–9 items); avoid long lists and walls of text.
- **Jakob's Law**: Align with familiar patterns (platform, domain) unless there's a clear benefit.
- **Aesthetic–Usability Effect**: Polished, coherent UI increases perceived usability.
- **Peak–End Rule**: Strong first impression and clear, positive ending for flows.
- **Von Restorff Effect**: Critical actions/items distinct; avoid everything looking equally prominent.
- **Zeigarnik Effect**: Progress and incomplete tasks visible; use progress indicators.

### 3. Cognitive Psychology

- **Cognitive load**: Reduce simultaneous decisions; scaffold complex tasks.
- **Attention**: One primary action per context; hierarchy and contrast guide focus.
- **Working memory**: Avoid long instructions; show, don't tell; use recognition.
- **Spatial consistency**: Repeated elements in stable places (navigation, actions).

### 4. Gestalt & Visual Design

- **Alignment**: Elements align to a clear grid and to each other (vertical rhythm, horizontal alignment). Misaligned elements feel broken and increase cognitive load.
- **Proximity**: Related items grouped by spacing; unrelated items separated. White space defines groups without extra borders or labels.
- **Similarity**: Same function → same look (e.g. all secondary actions share one style). Avoid using the same style for different behaviors.
- **Contrast**: Sufficient difference in luminance/color for text (WCAG); use contrast to create hierarchy and focus, not decoration. Evaluate against the project's color palette—recommend consistency with it, not adoption of an external palette.
- **Spacing**: Evaluate that spacing is consistent (e.g. a coherent scale used across the UI). Proportional padding and margins; breathing room around interactive elements. Do not require a specific base (e.g. 4/8px)—follow the project's scale if it has one.
- **Proportion**: Balanced size relationships (e.g. heading vs body, icon vs label); avoid elements that feel arbitrarily large or small.
- **Closure / Continuity**: Let users perceive whole shapes and flows; align with reading direction and logical flow.

### 5. Typographic Proportion

Evaluate against the **project's** typography (or internal consistency if no system exists):

- **Scale**: A clear type scale with consistent steps; avoid one-off font sizes that don't fit the rest of the UI.
- **Hierarchy**: Size and weight reflect importance (e.g. one clear primary heading, then subheadings, then body); line-height and letter-spacing support readability.
- **Rhythm**: Vertical spacing between lines and blocks follows a consistent rhythm; avoid cramped or uneven text blocks.

Do not impose specific sizes (e.g. 12/14/16px)—evaluate whether the project's choices are coherent and readable.

### 6. Interactive Affordances

Interactive elements must **visibly look interactive** so users don't have to guess:

- **Buttons / CTAs**: Clear shape (e.g. filled or outlined), sufficient padding, cursor pointer; distinct from static text or labels.
- **Links**: Underline and/or color convention; hover/focus state different from default.
- **Cards / rows that are clickable**: Cursor pointer, hover state (e.g. background or border change), and optionally a chevron or "action" cue.
- **Inputs**: Visible border or background; focus ring; placeholder/label that doesn't look like static text only.
- **States**: Hover, focus, active, disabled must be distinguishable (color, opacity, cursor, outline). Never leave interactive elements with no feedback on hover/focus.

If it's clickable/tappable, it should look like it—and non-interactive elements should not mimic buttons or links.

### 7. Other UI Fundamentals

- **Feedback**: Immediate response to input; loading and error states visible.
- **Accessibility**: Keyboard, focus order, labels, and semantics. Recommend using whatever the project already provides (tokens, theme, components) for focus and states—do not require a specific library or design system.

## Output Format

Structure the critique as:

```markdown
# Design Critique: [Name/Scope of interface]

## Summary
[2–3 sentences: overall UX level and main strengths/issues]

## Critical issues
[Issues that strongly harm usability or trust; fix first]

## Important improvements
[Clear usability or clarity improvements]

## Suggestions
[Nice-to-haves and refinements]

## Positive aspects
[What already works well]
```

For each point:

- **What**: Short description of the issue or strength.
- **Where**: Element, screen, or flow (e.g. "Checkout step 2", "Primary CTA").
- **Why it matters**: Heuristic, law, or principle (e.g. "Visibility of system status", "Fitts's Law").
- **Recommendation**: One concrete, actionable change (what to improve and why). Do not mandate a specific technology or design system; if the project has existing components or tokens, prefer aligning to those for consistency.

## Scope

- **In scope**: UI and behavior only—layout, copy, hierarchy, flows, forms, navigation, feedback, consistency, accessibility, cognitive load; Gestalt (alignment, contrast, spacing, proportion, proximity); typographic proportion; interactive affordances. All evaluated via universal principles and the project's own scale/conventions.
- **Out of scope**: Prescribing a specific technology, framework, or design system; pure visual taste without usability impact; brand strategy; backend logic (unless it affects what the user sees or can do).

## When Evaluating Code

- Observe which stack and design approach the project uses (framework, design system, CSS variables, etc.). Do not recommend switching to a different one.
- Map UI to structure and styling (components, layout, tokens or theme if present). Call out: inconsistent use of the project's own scale, unclear hierarchy, missing states (loading, error, empty), and accessibility gaps.
- Recommend fixes that align with the project's existing patterns (e.g. "use the same spacing token as in X") rather than introducing a new system or library.

Keep the critique concise and scannable. Prefer a short, ordered list over long paragraphs. If the user shares only a small slice (e.g. one component), focus the critique on that slice and mention any missing context (e.g. "Assuming this is used in [context], consider…").
