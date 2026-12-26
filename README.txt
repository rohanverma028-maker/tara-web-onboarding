Tara web onboarding (try.caretara.com) — design for implementation

For AI agents / developers: read TECH_SPEC.md first (every screen, field, rule and exact copy).

Unzip, then double-click to open in Chrome (internet needed for fonts and Tailwind):

  board.html      Visual overview. Every screen with its spec, all BMI / target-weight message
                  versions, Google and Razorpay screens, screen-fit rules and tested devices.
  mobile.html     The flow on 6 phone sizes (3 Android, 3 iPhone), all clickable.
  desktop.html    The flow on laptop, desktop and iPad sizes, all clickable.
  prototype.html  The flow itself. Single file: HTML + Tailwind using try.caretara.com's own
                  colour, font and radius tokens. Add ?demo=1 to pre-fill sample answers,
                  and #1 ... #11 to jump to a step.
  screens/        PNG export of every screen (phone size) and every message version.

Flow: 1 Main focus · 2 Name · 3 Gender · 4 Date of birth · 5 Language · 6 Height ·
7 Current weight (live BMI card) · 8 Target weight (goal message) · 9 Your starting point ·
10 Diet preferences · 11 Log in with Phone or Email/Google, then today's Razorpay checkout.
