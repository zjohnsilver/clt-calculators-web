---
paths:
  - "src/**/*.tsx"
  - "src/**/*.css"
  - "tailwind.config.ts"
---

# Styles

- No theme color is named after a Tailwind utility (`base`, `sm`, `lg`, `xs`): `text-base` would
  then mean both the font size and the color, and text renders in that color. After renaming one,
  stop the dev server, delete `.next` and start it again: the new color does not paint before.
