# Design System Specification: The Clinical Atelier

## 1. Overview & Creative North Star
**Creative North Star: "The Architectural Sanctuary"**

This design system rejects the sterile, anxiety-inducing aesthetics of traditional medical interfaces. Instead, it adopts the language of high-end architectural journals and luxury wellness. We move beyond "blue boxes" to create a "Digital Sanctuary"—an environment that feels structurally immutable yet breathably light.

To break the "template" look, we employ **Intentional Asymmetry**. Hero sections should utilize off-center layouts where high-quality dental photography (The "Human" element) overlaps with structured containers (The "Authority" element). By layering heavy navy components over airy, expansive white space, we communicate a balance of clinical rigor and patient comfort.

---

## 2. Colors & Surface Philosophy
The palette is rooted in `primary` (#00253b), providing a foundation of unwavering authority, punctuated by `secondary` (#006a6a) to provide a "breath of life" through professional teal.

### The "No-Line" Rule
Standard 1px borders are strictly prohibited for sectioning. We define space through **Tonal Sculpting**. To separate a testimonial section from a service grid, shift the background from `surface` (#f7f9fb) to `surface-container-low` (#f2f4f6). This creates a sophisticated, "soft-touch" boundary that feels modern and expensive.

### Surface Hierarchy & Nesting
Treat the interface as a series of physical planes.
*   **Level 0 (Base):** `surface` (#f7f9fb) – The canvas.
*   **Level 1 (Sections):** `surface-container` (#eceef0) – Large logical blocks.
*   **Level 2 (Cards/Modules):** `surface-container-lowest` (#ffffff) – Pure white elements that "pop" forward against the muted background.
*   **Level 3 (Interactive):** `surface-bright` (#f7f9fb) – For elements requiring immediate focus.

### The "Glass & Gradient" Rule
To elevate the clinical feel, use **Glassmorphism** for navigation bars and floating appointment modules. Apply `surface` with 80% opacity and a `24px` backdrop-blur. 
**Signature Texture:** Primary CTAs should use a subtle linear gradient from `primary` (#00253b) to `primary_container` (#003b5c) at a 135-degree angle. This adds a "brushed silk" depth that feels more premium than flat hex codes.

---

## 3. Typography: Editorial Authority
We utilize a dual-typeface system to balance clinical precision with approachable warmth.

*   **Display & Headlines (Manrope):** Chosen for its geometric precision and modern "tech" feel. Large scales (`display-lg` at 3.5rem) should be used with tight letter-spacing (-0.02em) to create a bold, editorial impact.
*   **Body & Labels (Inter):** The workhorse for readability. Inter’s tall x-height ensures that complex dental information remains legible even at `body-sm` (0.75rem).

**Hierarchy Principle:** 
Always pair a `headline-lg` in `primary` with a `body-md` in `on_surface_variant` (#42474e). The contrast between the deep navy and the softer slate grey prevents the layout from feeling visually "heavy" or aggressive.

---

## 4. Elevation & Depth
Depth in this system is a result of light physics, not CSS tricks.

*   **Tonal Layering:** Avoid shadows for static cards. Instead, place a `surface-container-lowest` (#ffffff) card on a `surface-container` (#eceef0) background. The change in luminance provides all the "lift" required.
*   **Ambient Shadows:** For floating elements (Modals/Quick-Actions), use a multi-layered "Ghost Shadow":
    *   `box-shadow: 0 10px 40px -10px rgba(0, 37, 59, 0.08);`
    *   Note the use of `primary` (#00253b) as the shadow tint rather than black. This maintains color harmony.
*   **Ghost Border Fallback:** When a border is essential for accessibility, use `outline_variant` (#c2c7ce) at **15% opacity**. It should be felt, not seen.

---

## 5. Component Guidelines

### Buttons: The "Foundation" Element
*   **Primary:** `primary` (#00253b) background, `on_primary` text. Use `xl` (0.75rem) rounded corners. Transitions should be `200ms ease-in-out`.
*   **Secondary (Clinical Teal):** `secondary_container` (#90efef) background with `on_secondary_container` (#006e6e) text. This is for "Booking" or "New Patient" actions.
*   **Tertiary:** No background. `primary` text with a subtle underline that expands on hover.

### Cards: The "Atelier" Grid
*   **Constraint:** No dividers. Use `xl` (0.75rem) corner radius.
*   **Imagery:** Professional dental imagery should have a subtle `0.5rem` inner radius to sit within the card container, creating a "frame within a frame" look.
*   **Spacing:** Use generous internal padding (minimum `2rem`) to denote luxury and breathing room.

### Form Inputs: The "Trust" Factor
*   **State:** Use `surface_container_highest` (#e0e3e5) for the input track.
*   **Focus:** Transition to a `2px` ghost-border of `primary` with a soft outer glow.
*   **Error:** Use `error` (#ba1a1a) text but keep the input background a soft `error_container` (#ffdad6) to avoid alarming the patient.

### Specialized Component: The "Trust Ribbon"
A horizontal ticker or staggered layout of high-quality, desaturated (silver-tinted) clinical certifications and doctor signatures. This uses `surface-dim` backgrounds to create a "foundation" at the bottom of pages.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical margins. If the left column is 6 units, make the right column 4 units to create an editorial flow.
*   **Do** use "Teal" sparingly. It is a surgical strike of color, meant to guide the eye, not overwhelm it.
*   **Do** invest in white space. If you think there is enough space, add 16px more.

### Don’t:
*   **Don’t** use pure black (#000000). Use `on_background` (#191c1e) for all "black" text to maintain the soft, premium feel.
*   **Don’t** use "Clinical Blue" (#0000FF) or "Hospital Green." Stick strictly to the `primary` navy and `secondary` teal.
*   **Don’t** use sharp 90-degree corners. Everything must feel "approachable," which requires the `md` to `xl` roundedness scale.