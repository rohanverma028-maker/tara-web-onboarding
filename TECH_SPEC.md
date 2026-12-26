# Tara web onboarding on try.caretara.com — tech spec

Owner: Shaurya. Design reference: `prototype.html` in this folder (open it in Chrome; add `?demo=1` to pre-fill sample answers and `#1` … `#11` to jump to a step). Screenshots of every screen are in `screens/`; every message version is in `screens/variants/`.

## What changes

Today, "Get my personalised plan" (and every other CTA on try.caretara.com) opens a phone-number popup, then a name + goal popup, then Razorpay.

New: every CTA opens an 11-step flow, one question per page. Step 11 replaces both popups. The Razorpay checkout itself is unchanged.

| # | Screen | Saves |
|---|--------|-------|
| 1 | What is your main focus? | `goal` |
| 2 | What should I call you? | `name` |
| 3 | Gender | `gender` |
| 4 | Date of Birth | `dob` |
| 5 | Select your language | `lang` |
| 6 | Height | `height` (cm) |
| 7 | Current Weight + live BMI card | `weight` (kg) |
| 8 | Target Weight + goal message | `targetWeight` (kg) |
| 9 | Your starting point | nothing (summary screen) |
| 10 | Diet Preferences | `dietPrefs` |
| 11 | Start your 3-day trial (Phone / Email tabs) | `phone` or `email`, then Razorpay |

Questions, options and defaults match the Tara app (`tara-app` onboarding).

## Design tokens (same as try.caretara.com, nothing new)

- Colours (HSL CSS variables): `--background 140 20% 98%`, `--foreground 160 30% 10%`, `--primary 152 55% 42%` (#30A66F), `--secondary 145 30% 94%`, `--muted 140 15% 95%`, `--muted-foreground 160 10% 45%`, `--border 140 15% 90%`, `--card 0 0% 100%`, `--destructive 0 84.2% 60.2%`.
- Radius `--radius: .75rem`. Buttons are pill (`rounded-full`), height 48px.
- Fonts: DM Sans (body), Plus Jakarta Sans (headings, `font-display`). TARA logo: Inter bold, uppercase, `tracking-[0.25em]`.
- Icons: lucide (already used by the site).
- Only exception: BMI colours use the Tailwind default palette (sky / amber / red) for underweight / overweight / obese.

## Page layout (every step)

- Page is exactly one screen tall: `height: 100dvh` (not `100vh`), so mobile browser bars never hide the button.
- Top bar: back arrow (step 1 goes back to the landing page), centred TARA logo, `n/11`, and a progress bar (`n / 11` wide, primary colour).
- Heading: centred, `text-3xl` (`md:text-4xl`), optional grey sub-line. The heading is fixed and never scrolls away.
- Middle: only this part scrolls. Content column max 448px (`max-w-md`), centred, 16px side padding. Keep 4px top padding inside the scroll area so the input focus ring is not cut off.
- Bottom bar: full-width primary pill button ("Continue", or "Start your 3-day trial" on step 11), disabled until the step is valid. Optional small grey line under it.
- Short screens (height ≤ 500px, e.g. phone held sideways): top bar 48px, heading `text-xl`, less padding, hide the line under the button.
- Selected option card: primary border + secondary background + filled check circle. Multi-select (diet) uses square checkboxes (`rounded-[4px]`).

## Steps

### 1 · What is your main focus?
Single select, required. Options (id → label): `weight_loss` Weight Loss, `thyroid` Thyroid, `pcos` PCOS & Periods, `mental_health` Mental Health, `diabetes` Diabetes, `hair_fall` Hair Fall, `gut_health` Gut Health, `heart_health` Heart Health.

### 2 · What should I call you?
Text input, placeholder "Your full name". Valid when trimmed length ≥ 2. Error under the field while invalid and not empty: "Name must be at least 2 characters".

### 3 · Gender
Single select, required: `female` Female, `male` Male, `other` Others.

### 4 · Date of Birth
Three dropdowns: Day (1–31), Month (Jan–Dec, saved 0–11), Year (1960–2020). Default 12 Jan 1990. Always valid.

### 5 · Select your language
Sub-line: "Tara will coach you in the language you're most comfortable with."
Single select, required: `hi` Hindi — "Mujhe aise baat karna pasand hai"; `en` English — "I prefer to talk/Type like this".

### 6 · Height
Big "5 ft 5 in" display with cm under it, plus two dropdowns: Feet 3–7, Inches 0–11. Default 5 ft 5 in. Save `height` in cm = round((ft × 12 + in) × 2.54).

### 7 · Current Weight
Stepper card: − / number input / +, "kg", and lbs under it (lbs = round(kg × 2.205)). Range 30–200, default 65. Continue is off while the typed number is outside 30–200.

Under the stepper, a BMI card updates live as the number changes. BMI = kg / (height in m)², shown with 1 decimal.

Card title: **"Your BMI is {bmi} which is considered {word}"**, then the message:

| BMI | word | icon tile | message |
|-----|------|-----------|---------|
| < 18.5 | underweight | sky | Let's build you up the healthy way. We'll use your BMI to create a plan that helps you gain strength and energy. |
| 18.5 – 24.9 | normal | secondary / primary | You're starting from a great place! Now we'll use your BMI to create a program tailored to your needs. |
| 25 – 29.9 | overweight | amber | You have some work ahead of you, but it's great that you're taking this first step. We'll use your BMI to create a weight loss program just for you. |
| ≥ 30 | obese | red | This is a brave first step, and you're not alone. We'll use your BMI to build a safe, steady plan that fits your life. |

Hide the card while the typed number is invalid.

### 8 · Target Weight
Same stepper, range 30–200, default 60. Under it, one message card (heart icon) decided by this logic. `pct` = Math.round(difference ÷ current weight × 100).

1. Target BMI < 18.5 → **no card, Continue off**.
2. Target > current:
   - If main focus is Weight Loss, or target BMI ≥ 25 → **no card, Continue off**.
   - Otherwise → title "Build strength: **gain {pct}%** of your weight", body GAIN.
3. Target = current → title "**Maintain weight**", body UTAH.
4. Loss with pct < 10 → title "Get moving: **lose {pct}%** of your weight", body UTAH.
5. Loss with pct ≥ 10 → title "Unlock health benefits: **lose {pct}%** of your weight", body AHA.

Bodies (bold part in foreground colour):
- UTAH: "Research from the University of Utah shows that even **just 5 minutes of daily exercise** can help you stay fit, boost your energy, and improve your sleep."
- AHA: "According to the American Heart Association, **losing 5% or more of your body weight can significantly reduce** your risk of heart attacks, high blood sugar, high blood pressure."
- GAIN: "Gaining slowly, with enough protein and regular meals, builds strength and energy instead of just weight."

### 9 · Your starting point
Summary screen, always valid. Two cards:

**BMI card** — label "Body Mass Index (BMI)"; a gradient bar with ticks 15 · 18.5 · 25 · 30 · 40 spaced **evenly** (each gap = 25% of the bar; position is linear inside each gap); a dark pill "You - {bmi}" above the marker dot; labels UNDERWEIGHT · NORMAL · OVERWEIGHT · HIGH under the bar (current one bold); then a coloured box:

| range | box title | box text |
|-------|-----------|----------|
| underweight | Low BMI | Building strength and a healthy weight will be your first focus. |
| normal | Healthy BMI | An excellent baseline to begin toning up and achieving your ideal body. |
| overweight | Above-healthy BMI | A steady, realistic plan can bring you back into the healthy range. |
| obese | High BMI | Small daily changes add up. We'll start gently and build from there. |

**Profile card** — "Profile" and four rows with small icon tiles: MAIN FOCUS (goal label), HEIGHT ("5 ft 4 in · 163 cm"), CURRENT WEIGHT ("72 kg"), GOAL ("Lose 8 kg" / "Maintain weight" / "Gain 3 kg"). Right 38% of the card: secondary background with a unisex cartoon figure whose body width grows with BMI (no gender, no photo). The SVG code is `figureSvg()` in `prototype.html`; it can be copied as-is.

### 10 · Diet Preferences
Sub-line "Select all that apply." Multi select, at least one: `vegetarian` Vegetarian, `non_vegetarian` Non-Vegetarian, `vegan` Vegan, `eggetarian` Eggetarian, `jain` Jain, `no_preference` No Preference.

### 11 · Start your 3-day trial
Sub-line "Continue with your phone number or email." Button "Start your 3-day trial"; line under it "Takes 10 seconds • Cancel anytime before day 3".

- Tab switch **Phone | Email** (grey pill track, white active tab). Default Phone.
- Phone tab: "Phone Number" label, fixed "🇮🇳 +91" box, input "10-digit mobile number" (digits only, max 10), grey line "No spam. We'll use this to start your plan on WhatsApp." Valid = 10 digits.
- Email tab: "Email" input (`you@example.com`), an "or" divider, and an outlined pill "Continue with Google" with the Google G logo. Valid = normal email format.
- Box "What happens next:" — "• ₹3 will be charged today", "• You'll approve ₹299/month", "• ₹299 will NOT be charged today".
- Continue with Google opens Google's own account chooser (Google Identity Services): full page on phone, popup on laptop. Picking an account fills the email and goes straight to Razorpay.

## After step 11 (keep today's backend flow)

Same calls the site makes today, with the extra answers added:
1. `/lead-webhook` + Meta Lead event (today fired after the phone popup).
2. `/create-subscription`, then Razorpay checkout, then `/order-status`.
3. Razorpay options unchanged: name "Tara Health Coach", description "AI Health Coach — ₹299/month (3-day free trial)", UPI AutoPay only, theme `#16a34a`. Pass `prefill.contact` as `+91XXXXXXXXXX` (the bare 10-digit number is ignored by Razorpay) and `prefill.email` when present.

Razorpay behaviour (checked on the real checkout):
- With a phone: opens straight on "Payment Options → UPI AutoPay".
- With only an email: Razorpay first shows "Contact details" and asks for the mobile number, then UPI AutoPay.

Screens: `screens/razorpay-1-contact-*.png` (email path) and `screens/razorpay-2-upi-*.png`.

## Open items for tech

1. **Email / Google path has no phone before Razorpay.** `/create-subscription` currently requires a phone and looks the user up by phone. It needs to accept email-only and pick up the phone Razorpay collects (from the payment / subscription webhook) to start WhatsApp.
2. **Google sign-in** needs a Google OAuth client for caretara.com (Google Identity Services). The prototype only shows a mock of Google's chooser.
3. **New fields** (`gender`, `dob`, `lang`, `height`, `weight`, `targetWeight`, `dietPrefs`) need to be stored against the lead so the WhatsApp intake can skip questions already answered.
4. **Lead capture moves later.** Today the phone is captured on the first popup; now it comes at step 11, so drop-offs in steps 1–10 are not captured. Consider saving answers locally and firing analytics per step.
5. No OTP in this design (same as today).

## Screen fit — tested

Checked automatically on every step, the Email tab, the Google chooser and both Razorpay screens: no sideways scroll, no cut text, heading and button always on screen, every option reachable.

- iPhone: SE 1st gen 320×568, SE 2nd/3rd 375×667, 12/13 mini 375×812, 12–14 390×844, 15/16 393×852, 15 Pro Max 430×932, 16 Pro Max 440×956
- Android: 360×640, 360×660 (Chrome with bars), Galaxy S8/S9 360×740, Galaxy A / Redmi 360×800, Galaxy S23/S24 384×854, Pixel 7 / Redmi Note 412×915, phone sideways 844×390
- Tablet: iPad mini 768×1024, iPad Air 820×1180
- Laptop / desktop: 1280×720, 1366×768, 1440×900, 1536×864, 1920×1080, 2560×1440

## Files in this folder

- `TECH_SPEC.md` — this file.
- `prototype.html` — the clickable flow, single file (HTML + Tailwind CDN + vanilla JS). Source of truth for copy, logic and styling.
- `board.html` — every screen side by side with notes.
- `mobile.html` / `desktop.html` — the flow inside six phone sizes / laptop and desktop sizes.
- `screens/` — PNG of each step (390×844) and the Razorpay / Google screens; `screens/variants/` — every BMI, target and starting-point version.
