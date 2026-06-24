# Appendix A – AI Prompts Used (Google Stitch / Gemini)

These prompts were used to generate the SafeNet mobile UI/UX prototype screens. Each prompt was iterated 2–3 times based on the initial output before arriving at the final design shown in the report.

---

## Master Design System Prompt
*(Used first to establish a consistent visual identity before generating individual screens)*

> Design a mobile app called **SafeNet**, a scam detection and reporting platform for the general public. The visual identity should feel trustworthy, secure, and calm — not alarming or overly "techy." Use a deep navy blue (#1B3A6B) as the primary brand colour, with a bright blue accent (#2563EB) for primary actions. Use a traffic-light system for risk states: red (#DC2626) for high risk/danger, amber (#F59E0B) for caution, and green (#16A34A) for safe/confirmed. Typography should be a clean sans-serif (Inter or Roboto), minimum 16sp for body text. Use rounded corners (12px radius) on cards and buttons, generous white space, and large touch-friendly buttons (minimum 44x44px). The overall tone should reassure an anxious user who may have just received a suspicious message. Generate a consistent component library (buttons, cards, input fields, navigation bar, status badges) before designing individual screens.

---

## 1. Splash / Welcome Screen
> Design a mobile splash/welcome screen for SafeNet. Include the SafeNet logo and wordmark centered on the screen, a short tagline such as "Verify before you trust," and two clear call-to-action buttons: "Login" (primary, filled) and "Continue as Guest" (secondary, outlined). Use the navy brand colour as the background with a subtle shield or lock icon motif. Keep the layout minimal — this is the user's first brand touchpoint.

## 2. Login / Sign Up
> Design a login/sign-up screen for SafeNet. Include input fields for email and password, a primary "Log In" button, a "Create Account" link, and social login icons (Google, Apple) as alternative options. Include a clearly visible "Continue as Guest" option for users who want to try the scam checker without registering. Use a shield-with-keyhole icon as the visual anchor. Keep form fields large with clear labels for accessibility.

## 3. Dashboard / Home
> Design the main dashboard/home screen for SafeNet, acting as the central navigation hub. Include: a greeting header with the user's name, a large, prominent "Check Now" call-to-action card for the Scam Checker, a summary widget showing recent report activity (e.g., "2 Pending, 1 Resolved"), a horizontally scrollable "Trending Scam Alerts" section with 2–3 alert cards, and a bottom navigation bar with icons for Home, Report Scam, Scam Alerts, and Profile. Prioritise the "Check Now" action as the single most visually dominant element on the screen.

## 4. Scam Checker
> Design the Scam Checker input screen for SafeNet. Include a single large multi-line text input field with placeholder text "Paste a suspicious message, link, or upload a screenshot here," a paste-from-clipboard icon button directly above the input field, an "Upload File" secondary option, and a large primary "Analyse" button below the input. Keep the screen minimal with no other competing actions — this is the platform's single most important task screen.

## 5. Analysis Result
> Design a scam analysis result screen for SafeNet using a traffic-light risk system. Show a large, full-width colour-coded banner at the top (red for high risk) with a bold risk percentage (e.g., "95% High Risk") and a short plain-language explanation (e.g., "This message shows signs of phishing"). Below the banner, show two clear recommended action buttons: "Report This Scam" (primary) and "Block Sender" (secondary). Include a collapsible "View Technical Details" section for advanced users that is hidden by default.

## 6. Report Scam Form (Multi-Step)
> Design a multi-step scam reporting form for SafeNet, broken into 4 separate steps to reduce cognitive load: (1) Select Scam Category — shown as a grid of icon-labelled cards (Phishing, Fake Website, Investment Scam, Impersonation, Other); (2) Upload Evidence — a drag-and-drop/upload area for screenshots or files; (3) Incident Description — a multi-line text field for additional context; (4) Review & Submit — a summary screen before final submission. Include a progress indicator at the top of each step (e.g., "Step 2 of 4") and a persistent "Back" button.

## 7. Scam Alerts Feed
> Design a scam alerts feed screen for SafeNet showing a scrollable list of trending scam warnings relevant to the user's region. Each alert should appear as a card with a severity colour badge, a short headline (e.g., "Fake Bank SMS Scam Circulating in KL"), a one-line description, and a timestamp. Tapping a card should imply navigation to a detail view with full information and safety recommendations.

## 8. Profile & Report Tracking
> Design a profile and report tracking screen for SafeNet. Include the user's basic profile information at the top, followed by a "My Reports" section listing submitted scam reports as cards, each with a colour-coded status badge (Pending – amber, Under Review – blue, Resolved – green) and the submission date. Below this, include sections for Notification Settings and Security Preferences, each represented as a simple list item with a chevron indicating it leads to a sub-screen.

---

## Notes on AI Usage Compliance
All prompts above were used to generate **initial visual concepts only**. Every screen was subsequently reviewed and refined by hand: colour values were adjusted to meet WCAG 2.1 AA contrast ratios, copy was rewritten in the student's own words, component spacing was manually corrected, and the final navigation logic and information architecture (Sections 1.10–1.11 of this report) were independently designed and verified against the generated screens rather than generated by AI. AI tools were used strictly for brainstorming and visual ideation, consistent with the assessment's permitted AI usage guidelines.
