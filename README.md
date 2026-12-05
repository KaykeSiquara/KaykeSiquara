<p align="center">
  <img src="assets/header.svg" width="100%" alt="Kayke Siquara Mendonça. UI/UX designer and front-end developer who ships what he designs, with accessibility verified by script, not by eye. Rio de Janeiro, Brazil: remote, hybrid or on-site, open to relocation.">
</p>

<p align="center">
  <a href="https://kayke-siquara-en.vercel.app"><img src="assets/btn-portfolio.svg" height="44" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/kaykesiquaramendonca"><img src="assets/btn-linkedin.svg" height="44" alt="LinkedIn"></a>
  <a href="mailto:kayke.siquara99@gmail.com"><img src="assets/btn-email.svg" height="44" alt="Email"></a>
</p>

<p align="center">
  <a href="https://github.com/KaykeSiquara/KaykeSiquara/blob/main/README.pt-BR.md"><b>Leia em português</b></a>
</p>

## About

UI/UX designer and front-end developer, the hybrid often called a UX engineer or a design engineer. I ship what I design: the screen in Figma and the component in React and TypeScript.

I do my best work on dense, data-heavy interfaces, such as financial tables, reconciliation, long forms and dashboards, and on what holds them up: design systems, strict TypeScript and WCAG 2.1 AA accessibility verified by script, not by eye.

Lately I have been building products around language models: an agent that people supervise, a design system for streaming text and approvals, and a visual assistant for screen reader users. All three are below, with demos that run in the browser, without an API key.

I work in English and Portuguese: fluent in English after a year living and studying in New Zealand, and native in Portuguese.

## Instituto INATOS · 2024 – 2026

A nonprofit running eight social programs for families in vulnerable situations. I owned the design and front end of its internal management system and took it from a Streamlit prototype to production, in place of a web of spreadsheets. It was delivered in 2026 and is still in use.

<p align="center">
  <img src="assets/impact.svg" width="100%" alt="Instituto INATOS in numbers: 117 screens, 15 modules with 5 access roles, 31 people in 4 departments using it every day, and 43% more documents in the same time. CSS from 151 KB to 69 KB, 4,292 hard-coded colors down to about 40 token utilities, 55 duplicated components down to 13 UI primitives, and TypeScript errors from 30 to 0.">
</p>

- **The success criterion came before the first screen.** The number on screen is the number that goes into the report, and whoever reads it can trace where it came from. Financial reporting is no longer late.
- **A design system from scratch.** An OKLCH palette derived from the four brand colors, one semantic role per hue, light and dark themes, and a seven-state contract for every control.
- **An action hierarchy that holds.** 49 buttons sat at about 2.4:1 contrast, and every action inherited the color of its context. 79 moved to primary, and only the 8 that destroy data stayed as danger.
- **Density without horizontal scrolling.** Five breakpoints, from 360 to 1920 px, built on container queries: tables become cards below 675 px, and the ID column stays pinned on tablet.
- **Accessibility, counted.** An audit of all 15 modules traced 247 findings to root cause. Accessible names on 257 of 257 fields and 80 of 80 icon-only buttons, focus trapped and returned in 56 dialogs, from 0, and `aria-sort` on 37 columns.
- **No server step.** Batch file renaming with the File System Access API, PDF OCR in the browser with review before saving, XLSX export and DOCX parsing.
- **Validated in the field.** All four departments, observed in real use throughout development, with their requests turned into a prioritized backlog shipped in Scrum sprints.

One report shaped the palette. A user could not tell an orange amount from a red one in a 14 px number, though both passed contrast. Measuring the perceptual distance in OKLab found the problem, and opening 36° between the hues fixed it.

<p align="center">
  <img src="assets/distance.svg" width="100%" alt="Two amounts, one orange and one red, that both passed contrast but looked alike. Moving orange to hue 56° and red to 20° opened 36° between them: 62% more distinct in the light theme and 80% in the dark one.">
</p>

## Open source

Five repositories, all MIT. BuyPilot and Lumos run their models in the browser, so the demos open without an account or an API key. Each one comes in English and Brazilian Portuguese, in light and dark themes, with a layout of its own for the phone and for the desktop.

<table>
  <tr>
    <td width="33%" valign="top"><a href="https://buypilot-app.vercel.app/demo"><img src="assets/s-buypilot.png" width="100%" alt="The BuyPilot home page: a purchasing agent for small businesses, next to the demo's result: split the purchase between two suppliers for R$ 7,000.80, with an invalid CNPJ flagged and a message waiting for approval"></a><br><b><a href="https://github.com/KaykeSiquara/buypilot">BuyPilot</a></b><br><sub>Purchasing agent · 55 tests</sub></td>
    <td width="33%" valign="top"><a href="https://siquara-system.vercel.app"><img src="assets/s-system.png" width="100%" alt="The ApprovalCard page in the S-System docs: an agent asks to send a counter-offer, with the old price struck through, the new one and Approve and Reject buttons"></a><br><b><a href="https://github.com/KaykeSiquara/s-system">S-System</a></b><br><sub>Design system for AI · 233 tests</sub></td>
    <td width="33%" valign="top"><a href="https://siquara-lumos.vercel.app"><img src="assets/lumos.png" width="100%" alt="Lumos on a desktop: an electricity bill chosen from the example photos and its reading, marked Fairly sure, with the reason"></a><br><b><a href="https://github.com/KaykeSiquara/lumos">Lumos</a></b><br><sub>Visual assistant · 33 tests</sub></td>
  </tr>
</table>

**[BuyPilot](https://github.com/KaykeSiquara/buypilot).** A purchasing agent for small businesses in Brazil. It reads supplier quotes pasted from email, WhatsApp or a PDF, extracts items, prices and terms with a small model that runs in the browser, checked line by line against the quote, converts everything to the unit that was ordered, flags risks such as an invalid CNPJ, a missing item or an expired quote, and drafts the reply. The plan, each tool call and each decision are on screen, every value links back to the passage it came from, and nothing is sent until a person approves it. An eval set of 83 generated quotes with an answer key runs in CI. [Live demo](https://buypilot-app.vercel.app/demo).

**[S-System](https://github.com/KaykeSiquara/s-system).** A React design system for interfaces where a model writes, decides or acts. Next to eight base components it has six for AI: streaming text, confidence, citations, tool calls, agent plans and approvals, each checked against an eight-state contract from idle to cancelled. Streaming text reaches screen readers one sentence at a time, and a test counts the announcements. It ships an MCP server and a lint for coding agents, and a Figma plugin that runs contrast-gate on Figma Variables. [Documentation](https://siquara-system.vercel.app).

**[Lumos](https://github.com/KaykeSiquara/lumos).** A visual assistant for people who are blind or have low vision. Pick a photo and it describes the scene, reads the text and answers follow-up questions, by text or by voice. It was designed for a screen reader first: focus moves to the next step, answers are announced by sentence, and each one ends with how sure the model is, shown as a word and filled marks rather than colour alone. Text is read on the phone with Tesseract.js and scenes are described by a small vision model in the browser, so the photo never leaves the device. [Live demo](https://siquara-lumos.vercel.app).

**[contrast-gate](https://github.com/KaykeSiquara/contrast-gate).** A dependency-free WCAG 2.1 contrast gate for design tokens that keeps readability, which is contrast, apart from distinguishability, which is distance in OKLab. 37 tests. The failing line below is real: it came from my own portfolio.

<p align="center">
  <img src="assets/gate.svg" width="100%" alt="contrast-gate running in npm run build: two dark theme pairs pass, the light theme placeholder fails at 2.03:1 against a minimum of 4.5, and the build stops with exit code 1 before vite build.">
</p>

**[react-keyboard-primitives](https://github.com/KaykeSiquara/react-keyboard-primitives).** A dependency-free headless combobox and dialog for React, where keyboard behavior is the product. The combobox points at options with `aria-activedescendant` instead of moving focus, and the dialog's focus trap is written by hand. 29 tests.

<p align="center">
  <img src="assets/keyboard.svg" width="100%" alt="A combobox for an accounting period. The arrow keys move the active option through the months and Enter picks February, while the focus ring never leaves the input and expect(input).toHaveFocus() passes.">
</p>

## Stack

<p align="center">
  <img src="assets/stack.svg" width="100%" alt="Design: Figma, Figma Make, design tokens, OKLCH, WCAG 2.1 AA. Front end: React 18 and 19, TypeScript, Next.js, Vite 6, Tailwind CSS v4, Radix UI, TanStack Query, Motion, Recharts. AI: Transformers.js, Zod, MCP, evals, Web Speech API. Quality: Vitest, Testing Library, Playwright, axe. Delivery: GitHub Actions, Vercel, Docker, Git. Also Python, SQL and PowerShell. The palette of these images, measured on its card color: 14.47:1, 8.59:1, 9.46:1, 7.22:1 and 4.91:1.">
</p>

## Decisions I keep making

- **Contrast is a test, not an opinion.** A pair that drops below its minimum fails the build.
- **Readable and distinguishable are different questions.** Contrast answers the first, OKLab distance the second.
- **Color is never the only signal.** A status carries a symbol and a word as well.
- **Focus stays where the user is.** Every dialog traps it and gives it back.
- **Motion is optional.** Every animation on this page stops for people who ask their system for reduced motion.

## Education and certifications

**Systems Analysis and Development** · UNISUAM, Rio de Janeiro · 2025 – 2027 (in progress)

- **Google Developer Program:** Learn Accessibility, Learn Performance
- **freeCodeCamp:** JavaScript, Responsive Web Design, Front-End Development Libraries
- **Udemy:** UX & Design Thinking, Pro Figma | UI Design
- **SCRUMstudy:** Scrum Fundamentals Certified

<p align="center">
  <sub>If a repository here claims more than it measures, open an issue on it. That is a bug, and I would like to know.</sub>
</p>
