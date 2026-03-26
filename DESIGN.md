# Design System Specification: Clinical Precision & Editorial Calm

## 1. Overview & Creative North Star: "The Curated Clinical"
The North Star for this design system is **"The Curated Clinical."** In a high-stakes hospital residency environment, the UI must transcend the "database" look. We are moving away from the rigid, boxed-in structures of legacy medical software toward an editorial, high-end experience that feels like a premium medical journal.

The system breaks the "template" look by utilizing **intentional asymmetry**—offsetting calendar headers and using wide, breathing margins—and **tonal depth**. We prioritize legibility and data density without visual clutter, using sophisticated layering to guide the resident's eye through complex rotation schedules.

---

## 2. Colors & Surface Philosophy
This system is built on a "Clinical Blue" foundation, utilizing high-contrast tones for readability and soft greys to reduce cognitive fatigue during long shifts.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to section off content. Boundaries must be defined solely through background color shifts.
- Use `surface-container-low` for secondary sidebars.
- Use `surface` for the primary work area.
- Use `surface-container-lowest` for cards and active data modules.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. 
- **Base Layer:** `surface` (#f7f9fc).
- **Secondary Workspaces:** `surface-container` (#eceef1).
- **Interactive Modules:** `surface-container-lowest` (#ffffff) to provide a "lifted" feel against the cooler background.

### Glass & Gradient Rule
For persistent navigation or floating action bars, use **Glassmorphism**. Apply `surface-container-lowest` at 80% opacity with a `backdrop-blur` of 12px.
- **Signature CTA:** Use a subtle linear gradient for primary buttons, transitioning from `primary` (#003b72) to `primary_container` (#00529b) at a 135-degree angle. This adds "soul" and depth to critical actions like "Confirm Rotation."

---

## 3. Typography: The Editorial Authority
We pair the geometric precision of **Manrope** for high-level branding with the utilitarian clarity of **Inter** for data-heavy scheduling.

*   **Display & Headlines (Manrope):** Large, bold, and authoritative. Use `display-md` for dashboard overviews to provide an immediate sense of place.
*   **Body & Labels (Inter):** Optimized for the "dense data" requirement. `body-sm` (0.75rem) and `label-sm` (0.6875rem) are your workhorses for calendar events and resident names.
*   **Hierarchy Tip:** Contrast `headline-sm` in `on_surface` with `label-md` in `primary` to denote categories without needing icons or boxes.

---

## 4. Elevation & Depth: Tonal Layering
We reject traditional drop shadows in favor of **Tonal Layering**.

### The Layering Principle
Depth is achieved by "stacking." A resident's profile card (`surface-container-lowest`) sits on a rotation track (`surface-container-low`), which sits on the global background (`surface`). This creates a soft, natural lift.

### Ambient Shadows
If a "floating" element (like a modal or dropdown) is required:
- **Blur:** 24px - 40px.
- **Opacity:** 4% - 6%.
- **Color:** Use `on_surface` (#191c1e) but never pure black.

### The "Ghost Border" Fallback
If contrast testing fails, use a **Ghost Border**: `outline_variant` (#c2c6d3) at **15% opacity**. This provides a hint of structure without the "grid-lock" feel of legacy apps.

---

## 5. Component Guidelines

### Buttons
*   **Primary:** Gradient (`primary` to `primary_container`), `xl` roundedness (0.75rem), `on_primary` text.
*   **Secondary:** `surface-container-high` background, no border, `primary` text.
*   **Tertiary:** Ghost style, `primary` text, no background except on hover.

### Cards & Lists (The "No-Divider" Rule)
Forbid the use of divider lines in resident lists or schedule tables.
*   **Separation:** Use `spacing-4` (0.9rem) of vertical whitespace.
*   **Alternating Tones:** Use a subtle shift from `surface` to `surface-container-low` for zebra-striping in dense tables.

### Input Fields
*   **Default:** `surface-container-highest` background, `sm` (0.125rem) bottom-only accent in `outline` on focus.
*   **Error State:** Background shifts to `error_container`, text becomes `on_error_container`.

### Specialized Medical Components
*   **Rotation Chips:** Use `secondary_container` for "Off-Service" and `primary_fixed` for "Core Rotation." Use `label-md` for typography.
*   **Shift Blocks:** In the calendar, use `xl` roundedness (0.75rem) for shift blocks to contrast against the sharp-edged grid of the time-scale.
*   **Status Indicator:** Use `tertiary` (#642a00) for "On-Call" status—the warm orange provides a high-contrast "alert" that breaks the blue/grey clinical palette.

---

## 6. Do’s and Don’ts

### Do
*   **DO** use whitespace as a functional tool. If data feels cramped, increase the container to `spacing-10` rather than adding a border.
*   **DO** use `surface-tint` sparingly to highlight the "Current Time" or "Active Resident."
*   **DO** ensure all interactive elements have a minimum target of 44px, even if the visual "chip" is smaller.

### Don’t
*   **DON’T** use pure black (#000000) for text. Always use `on_surface` (#191c1e) to maintain the premium, soft-clinical feel.
*   **DON’T** use standard Material Design "Elevated Cards" with heavy shadows. Stick to tonal shifts.
*   **DON’T** crowd the calendar. If a day has more than 5 rotations, use a "+X more" label in `primary` instead of shrinking the typography.

---

## 7. Spacing & Rhythm
The system uses a 0.2rem base unit. 
- **Container Padding:** Always use `spacing-6` (1.3rem) or `spacing-8` (1.75rem) for outer margins.
- **Internal Grouping:** Use `spacing-2.5` (0.5rem) to group related data points (e.g., Resident Name + PGY Level).
- **Section Breaks:** Use `spacing-16` (3.5rem) to separate different modules (e.g., "Daily Schedule" from "Monthly Overview").