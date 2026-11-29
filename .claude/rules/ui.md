---
paths:
  - "src/**/*.tsx"
  - "src/**/*.css"
---

# Screens

The colors and sizes are `tailwind.config.ts`; the approved screens are `docs/design/`. Where an
approved design draws something else, the design stays.

## Forms

- **Calcular is a button, never a live result.** Changing a field afterwards keeps the last result
  on screen, dimmed, under a "Desatualizado" notice.
- **An explanation goes behind the field's "?"** (`help` on `Field`), never in an inline hint line.
  A line under a control is only for state that the input produces ("= R$ 45,00 de desconto").
- **A choice between two options is `RadioOptions`** under a label naming what is chosen, never a
  segmented control, which reads as tabs switching the view.
- **A field that usually repeats another follows it until typed in**: the base salary follows the
  salary, the food allowance discount after the adjustment follows today's (when the form starts
  without one; `DEFAULT_FORM` sets both).
- **The form opens filled with `DEFAULT_FORM`**, everything but the salary, so Calcular is one field
  away.

## Before a front-end PR

On every screen the change touches, at 375 and 1280, measured in the running page and never judged
by eye:

- no sideways scroll, no clipped label;
- contrast: body and placeholder text 4.5:1 or more against what is behind it, large text 3:1
  (`subtle` passes on `paper`, `card` and white, not on `hover`; `arrears` fails on `paper`);
- keyboard: Tab reaches every control in reading order, with a focus ring that can be seen
  (`focus-halo`, or the box's own ring);
- names: a control with no visible text has an accessible name;
- touch: at 375, 44×44px (`h-control`) or that much room around it; the "?" of `HelpHint` (18px) is
  the one smaller piece, and a new one is not added;
- motion: with reduced motion nothing essential is lost and nothing new keeps moving;
- states: hovered, disabled, refused and empty were each seen, with real copy;
- a column of figures has `tabular-nums`.

What fails is fixed, or named in the PR as not verified.
