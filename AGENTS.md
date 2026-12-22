# Sentient

Read `VISION.md` before making product decisions and `FEATURES.md` when checking scope or acceptance criteria.
Use `POC.html` to study how the Surface changes as context evolves.
Treat its data, layout and action outcomes as illustrative.

## Motion and interaction decisions

- Give every interaction immediate feedback and animate every visible state change without hard cuts. Preserve continuity when interrupted, reversed or updated in the background.
- When the right animation or interaction is uncertain, use tools to prepare two or three named alternatives for the author to choose from. Explain the difference in what the user sees or does and recommend one.
- When timing, gestures or spatial continuity affect the choice, show working prototypes using the same content and starting state. For familiar patterns, established animation names and short descriptions can be enough.
- Verify rapid repeats, interruption, back navigation, reduced motion and state preservation. Keep controls usable throughout the transition.

## Styling

Ship one coherent visual style initially.
Keep color, typography, spacing, shape, elevation, materials and motion in reusable theme definitions.
Use shared components and semantic style values so future visual changes leave interaction logic, accessibility and user state intact.
Keep theme selection and additional styles out of the initial product.

Liquid Glass, Material Design, Nothing Design and Omarchy are references for future exploration.
They do not prescribe the initial style or require replica themes.
