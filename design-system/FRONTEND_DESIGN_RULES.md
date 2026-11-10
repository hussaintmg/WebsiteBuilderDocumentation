# Frontend Design & UI/UX Standards (Tailwind CSS Profile)

> **Applicability:** This document describes a Tailwind-oriented design system profile. Use it when Tailwind is already selected or explicitly requested. For projects using CSS Modules, vanilla CSS, Sass, styled-components, another utility framework or a design-system package, preserve the existing styling architecture and translate only the relevant visual principles. This document does not authorize a framework migration.


> **Core principle:** Build an interface that helps its intended users complete their real tasks clearly, accessibly, and confidently. A distinctive visual direction is valuable when the brief calls for one. Tailwind, custom fonts, glass effects, 3D, and animation are optional choices, not a quality checklist.

> **How to read this catalogue:** The specific visual recipes below are examples for projects that select this design profile. They do not override the user's requirements, the project's existing design system, accessibility needs, performance constraints, or the [Engineering Excellence Playbook](../modules/ENGINEERING_EXCELLENCE_PLAYBOOK.md). A rule about a selected pattern applies only when that pattern is actually in scope.

---

## 👑 0. The Law of Original & Bespoke Design ("Design Apna Banana Hai - No Blind Copying from Docs")

> **CRITICAL ARCHITECTURAL DIRECTIVE FOR ALL AGENTS & DEVELOPERS**:
> - **Documentation is an Architectural Blueprint, NOT a Static Template**: All code snippets, color palettes, card layouts, and dummy examples in `Main-docs` exist to define **mechanics, structural rules, and behavioral contracts** (e.g. dynamic `h-dvh` sidebars, floating label transitions, hybrid desktop table vs mobile cards, marquee drag selection math, keyboard event stacks).
> - **NEVER Blindly Copy Documentation Design**: You must NEVER copy-paste the exact dummy colors, placeholder cards, or generic mock themes verbatim from the documentation into the project.
> - **Design for this product:** Where a product has a visual identity, preserve and apply it. When a new visual direction is requested, ground the palette, typography, components, and content hierarchy in the audience, product subject, and workflows. Do not add visual effects that compete with task clarity or accessibility.

### 🏷️ 0.1 Product Branding and Favicon Assets (When Needed)

For a public-facing branded product, provide the logo and browser/app icons needed by its platforms. An internal tool, prototype, API, or unbranded project may not need a full asset suite. Follow the selected framework's supported formats and the brand's actual light/dark behavior.

Choose a complete favicon/PWA asset suite only when the deployment targets and product features use those formats. Canva and other design tools are optional workflows, not project requirements. Verify asset clarity at the sizes and backgrounds where users will see them.

---

## 🎨 1. Tailwind CSS Standard (When Tailwind Is Selected)

Tailwind CSS (v3 / v4) is used by this design profile. Do not migrate an existing application to Tailwind solely to follow this document; preserve its current styling system.
- Enable `darkMode: 'class'` for seamless Dark/Light dual theming.
- Use Tailwind utility classes for layout, flexbox, grid, spacing, and responsive design (`sm:`, `md:`, `lg:`, `xl:`, `2xl:`).
- Cross-reference full architecture in [`DESIGN_ARCHITECTURE.md`](./DESIGN_ARCHITECTURE.md).

---

## 🔠 2. Typography & Bespoke Fonts

Choose typefaces for the product's tone, reading comfort, language coverage, loading cost, and existing brand. System fonts are valid when they fit. The following fonts are examples, not a required shortlist:
- **Display & Headings**: Neofolio, Nexo Kora, Bierika, OSIRIS, or Clash Display.
- **Body & UI**: Plus Jakarta Sans, Outfit, or Inter.
- Typography hierarchy in Tailwind:
  - `h1`: `text-4xl lg:text-5xl font-extrabold tracking-tight text-slate-900 dark:text-white`
  - `h2`: `text-2xl lg:text-3xl font-bold tracking-tight text-slate-800 dark:text-slate-100`
  - `h3`: `text-xl font-semibold text-slate-800 dark:text-slate-200`
  - `body`: `text-base leading-relaxed text-slate-600 dark:text-slate-300`
  - `caption`: `text-xs font-medium text-slate-500 dark:text-slate-400`

---

## 💎 3. Glassmorphism & Hover Glow Cards

Optional glass-card example for a product whose visual language benefits from this treatment:

```tsx
<div className="rounded-2xl border border-slate-200/80 dark:border-white/10 bg-white/70 dark:bg-slate-900/60 backdrop-blur-xl p-6 shadow-sm hover:shadow-glow-sky hover:border-sky-400/40 transition-all duration-300 hover:-translate-y-1">
  {/* Card Content */}
</div>
```

---

## ⚡ 4. Animations: Framer Motion, GSAP & Free 3D Models

1. **Motion library**: Use the project's existing motion tools or native CSS when motion improves feedback or understanding. Framer Motion is one option for React; it is not mandatory. Exit animation APIs are optional and must not delay meaningful feedback or block interaction.
2. **GSAP & ScrollTrigger**:
   - For scroll-driven storytelling, parallax sections, and complex timeline sequences.
3. **Three.js & 3D models (only when a spatial interaction serves the product)**:
   - **Scope**: Include a 3D scene when the product brief or task calls for spatial interaction and it serves the user. A direct user request is sufficient; otherwise do not add 3D as decoration by default.
   - Choose model fidelity and inspection depth for the user task, target devices, accessibility, and measured rendering budget. Use assets whose license permits the intended use; free/CC0 is one possible source, not the only permitted one.
   - Inspect individual meshes, pivots, materials, and bones when they affect the interaction or model correctness:
     - Audit every part's geometry, world coordinates, pivot alignment, scale $(1, 1, 1)$, and surface normals.
     - Verify PBR materials (`roughness`, `metalness`, `envMapIntensity`, soft shadows, and power-of-two textures).
   - **3D Staging & Inspection Tools**: Pre-inspect and validate models in the **Three.js Editor** (`threejs.org/editor`) or our built-in `<ThreeModelInspector />` component before deploying.
   - **Animation specification**: For complex motion, define the intended states, trigger, timing, camera or object movement, interaction, reduced-motion behavior, and fallback at the level needed for a reliable implementation.
   - **Performance**: Set device-appropriate asset, polygon, draw-call, and memory budgets for the actual experience. Dispose GPU resources on teardown. The linked 3D architecture is an implementation reference, not a requirement to introduce WebGL.
   - **Master Architecture**: Cross-referenced with [`design-system/THREEJS_3D_MODEL_ARCHITECTURE_AND_INSPECTION_SYSTEM.md`](./THREEJS_3D_MODEL_ARCHITECTURE_AND_INSPECTION_SYSTEM.md).

---

## 🎯 5. Icon Ecosystem & Animated Lottie

Integrate high-quality vector and interactive animated icons:
- **Static Icons**: `lucide-react`, `@fortawesome/react-fontawesome`, Google Material Symbols.
- **Animated Vectors & Lottie**:
  - **Lordicon** (`https://lordicon.com/` / `lordicons.com`): Interactive morphing micro-icons.
  - **Icons8** (`https://icons8.com/`): Expressive UI status illustrations.
  - **LottieFlow** (`https://lottieflow.com/`): Micro-interaction switches and triggers.
  - **LottieFiles** (`https://lottiefiles.com/`): Hero scenes and empty states.

---

## 📝 6. Form Labels and Input Guidance

Every input needs an accessible name and clear instructions where they help. Use a persistent visible label or an equivalent accessible labeling pattern; placeholders may illustrate an example but should not replace the label. Floating labels are optional and should be checked for readability, zoom, focus, error states, and small viewports.

---

## 🖱️ 7. Interactive Elements & Layout Guardrails

The following are selectable patterns, not universal layout requirements. Keep interactive targets discoverable and operable with pointer, touch, and keyboard input. Apply the layout best suited to the product and established platform conventions.

1. **Pointer affordance**: Where the platform uses a pointer cursor, apply it to pointer-interactive elements. Preserve the correct semantic control and keyboard behavior; a cursor style does not make a non-semantic element accessible.
2. **Custom Sleek Scrollbars**: Styled with thin dimensions and semi-transparent thumb.
3. **Fixed Resizable Sidebar (Desktop)**:
   - Position: `fixed top-0 left-0`.
   - Height: `h-dvh` (Dynamic viewport height).
   - Resizable width handle with drag listener and `localStorage` memory.
4. **Toast Notifications**: Interactive animated toasts with hover-to-pause and glowing status borders.
5. **Mobile navigation**: Choose tabs, top navigation, drawers, or another pattern based on user tasks, information architecture, platform conventions, and viewport behavior. A fixed bottom bar and "More" drawer are examples, not defaults.
6. **Mobile Dashboard Navigation (Floating Bottom-Center "Menu" Pill & Dual Close Controls)**:
   - A compact menu button that opens a navigation drawer is one dashboard option. Provide an obvious close path, suitable focus handling, and backdrop behavior when a backdrop is used.
7. **Zero-Bar, Zero-Icon Top-Hold Draggable Modals & Popups**:
   - Draggable dialogs are an optional desktop interaction. If used, provide an accessible drag handle, keep the dialog reachable within the viewport, and prevent drag gestures from stealing input interactions. On touch devices, avoid gesture conflicts and select a layout that fits the content.
8. **Apple macOS 3D Genie Origin-Morph & Button Absorb Standard**:
   - Cross-referenced with master specification [`design-system/APPLE_GENIE_ORIGIN_MORPH_SYSTEM.md`](./APPLE_GENIE_ORIGIN_MORPH_SYSTEM.md).
   - Contextual modals, forms, dropdowns, and confirmation boxes emerge from the exact coordinates of the clicked button (3D Genie unfold).
   - On close, the modal rolls/sucks back down into that same button, while the source button visually elevates (`translate-y-[-3px]`), glows, and plays a tactile 'absorb/catch' bounce.

---

## 🎬 8. Optional Button Animation Catalogue (100 Hover & 100 Task Presets)

Cross-referenced with master specification [`design-system/PREMIUM_BUTTON_ANIMATION_SYSTEM.md`](../design-system/PREMIUM_BUTTON_ANIMATION_SYSTEM.md), [`design-system/TASK_ANIMATED_BUTTONS_SYSTEM.md`](./TASK_ANIMATED_BUTTONS_SYSTEM.md), and [`design-system/ROW_CARD_DELETE_DUSTBIN_ANIMATION.md`](./ROW_CARD_DELETE_DUSTBIN_ANIMATION.md).

1. **Animation catalogue**: The 100 hover and 100 task-specific presets are optional references. Select an animation only when it communicates state or action more clearly than a simple, accessible indicator.
2. **Loading feedback**: A spinner, progress bar, inline label, skeleton, or no indicator may fit depending on duration and task. Keep status truthful, accessible, and non-blocking.
3. **The Minimum Cycle & Looping Law**:
   - Slow API calls: Animation continuously loops smoothly without jitter.
   - When a request completes, reflect the real result promptly. Motion may settle gracefully, but must not delay success/error feedback, allow duplicate submits, or conceal the final data state.
4. **Success and error feedback**: Communicate a result as soon as the operation outcome is known. A decorative animation may continue only if it does not delay, obscure, or contradict that result.
5. **The Universal Hover Animation System Across 9 Categories**:
   - Cross-referenced with [`design-system/MASTER_HOVER_ANIMATION_SYSTEM.md`](./MASTER_HOVER_ANIMATION_SYSTEM.md).
   - Hover effects are optional and apply only to devices and components where they improve feedback. Do not make hover the sole way to reveal information or operate a control.
