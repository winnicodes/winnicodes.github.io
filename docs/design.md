---
name: winnicodes
description: Two colours from the monogram, one typeface, and pictures of the tools.
colors:
  slate: "#24333d"
  paper: "#eff0f1"
  quiet-light: "#55646e"
  quiet-dark: "#abb7bf"
  line-light: "#cdd2d6"
  line-dark: "#43545f"
typography:
  body: { family: Host Grotesk, size: 1.0625rem, weight: 400, lineHeight: 1.55 }
  heading: { family: Host Grotesk, size: "1.875rem to 2.5rem", weight: 600, tracking: -0.025em }
  small: { family: Host Grotesk, size: .9375rem, weight: 400 }
rounded: { picture: 14px, control: 8px }
---

# Design

- **Two colours.** Slate and paper from the monogram. They swap places in dark mode, which follows the system. All other colour comes from the pictures.
- **The index stays.** On a wide screen the list of tools stands still on the left and the right side shows only the chosen tool. A click swaps it at once, scrolling snaps to the next. On a phone the list is on top and the tools follow below each other.
- **One tool, one screen.** On a wide screen the picture takes the height that the text below leaves free, so the button is visible without scrolling. The page stays centred.
- **Spacing** runs on 8, 12, 16, 24, 32, 48. Tight inside a tool, wide between two tools.
- **One pointer.** The middle piece of the monogram, turned to the side, marks the current tool. It is the only thing that moves, the tools only fade in.
- **Same order for every tool.** Picture (16:10), name, one or two sentences, one button, the link to GitHub, three facts.
- **One button per tool.** Demo, download or installation. Everything else is an underlined link.
- **Pictures come from the repositories.** Each tool shows its own cover picture, 16:10, the same on every screen.
- **Type follows the browser.** Sizes and breakpoints are relative, so a larger default font size works.
- **Round where it is a surface.** Pictures 14px, buttons and focus rings 8px. The monogram and its pointer keep their sharp edges. Hairlines divide, no shadows, no gradients, no cards.
- **Nothing from outside.** The typeface is self-hosted, no analytics and no external API.
