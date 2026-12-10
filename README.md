# StudySprint – Responsive Landing Page (Figma)

**Course:** IPS – UI/UX using Figma
**Student:** <your name> | **Roll no.:** <roll no.>
**Figma file:** https://www.figma.com/design/cHUasxscY8RWnCCXnLCsYZ  *(set sharing to "Anyone with the link can view")*

## 1. Product & Target Audience
**StudySprint** is a fictional study-planning platform that turns a syllabus into simple daily study sprints.

**Intended users:** college students (18–24) who juggle lectures, assignments and exams and find revision planning stressful. They use phones heavily, so the design includes a dedicated mobile layout and a scannable, single-column flow.

## 2. Design Choices
- **Mood:** calm but energetic – a trustworthy indigo with a warm orange accent reserved for the main call to action.
- **Hierarchy:** one clear primary action ("Start Free") repeated in the header, hero and call-to-action band.
- **Whitespace:** 8 px spacing rhythm (8, 16, 24, 32, 64, 96) for readability.
- **Layout:** Auto Layout on every section, card, button and header so content reflows between the desktop (1440 px) and mobile (390 px) pages.
- **Accessibility:** the orange button uses dark text (Neutral/900) because white on orange fails the 4.5:1 contrast ratio; buttons are 48 px tall.
- **Illustration:** the hero uses an editable "Today's Sprint" app mockup built from shapes and text, not a flat image.

## 3. Shared Styles
### Color styles (11)
| Name | Hex | Use |
|---|---|---|
| Primary/600 | #4F46E5 | Logo, links, call-to-action band |
| Primary/700 | #4338CA | Badge text |
| Primary/100 | #E0E7FF | Progress track, badge background |
| Primary/50 | #EEF2FF | Hero background, icon tiles |
| Accent/500 | #F97316 | Primary buttons |
| Accent/600 | #EA580C | Primary button hover |
| Neutral/900 | #111827 | Headings, button text |
| Neutral/600 | #4B5563 | Body text |
| Neutral/200 | #E5E7EB | Borders, dividers |
| Neutral/50 | #F9FAFB | Footer, task rows |
| Neutral/0 | #FFFFFF | Backgrounds, cards |

### Text styles (9) – Font: Inter
| Style | Size / Line height | Weight |
|---|---|---|
| H1 | 56 / 64 | Bold |
| H1/Mobile | 40 / 48 | Bold |
| H2 | 36 / 44 | Bold |
| H2/Mobile | 28 / 36 | Bold |
| H3 | 20 / 28 | Semi Bold |
| Body Large | 18 / 28 | Regular |
| Body | 16 / 24 | Regular |
| Button | 16 / 24 | Semi Bold |
| Caption | 14 / 20 | Regular |

### Effect style (1)
Shadow/Card – soft drop shadow used on feature cards and the app mockup.

## 4. Reusable Components
1. **Button** – component set with Type (Primary, Secondary) and State (Default, Hover); editable label.
2. **Nav Link** – component set with Default and Active states; editable label.
3. **Feature Card** – swappable icon plus editable title and description.
4. **Header** – component set with Desktop and Mobile variants (logo, nav links, CTA / menu icon).
5. **Logo**, **Footer Column**, and icons (Calendar, Progress, Bell, Menu).

## 5. Page Structure
**Desktop (1440 px):**
1. **Header:** logo, links (Features, How it Works, Pricing, Contact), "Start Free" button.
2. **Hero:** badge, H1 "Plan smarter. Study calmer.", description, primary + secondary buttons, app mockup.
3. **Features:** three cards – Smart Study Planner, Progress Tracker, Exam Countdown Alerts.
4. **Call-to-action band:** "Ready to ace your exams?" + button.
5. **Footer:** logo, tagline, three link columns, copyright.

**Mobile (390 px):** header collapses to logo + menu icon, hero and mockup stack vertically, buttons go full width, cards stack in one column.

## 6. Figma File Contents
- **Components** section – all components, variants and icons.
- **Landing – Desktop (1440)** and **Landing – Mobile (390)** frames.
- **About this design** frame – short written explanation of users and design choices.

## 7. Submission
- Figma link: https://www.figma.com/design/cHUasxscY8RWnCCXnLCsYZ
- Screenshots in `/screenshots` (desktop.png, mobile.png)
