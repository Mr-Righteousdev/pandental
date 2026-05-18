# DESIGN BRIEF — Pan Dental Surgery Website Redesign
> This file is a brief for the AI design agent using Impeccable + OpenCode.
> Read this fully before starting. Then run `/impeccable craft` to begin.

---

## PROJECT OVERVIEW

**Client:** Pan Dental Surgery *(direct client — website selected by client)*
**Current Website:** https://pandentalsurgery.com
**Type:** Private Dental Clinic
**Goal:** Completely redesign the website from the ground up — fixing every
identified weakness while keeping the clinic's core information intact.
The result must look modern, feel trustworthy, and convert visitors
into booked patients on the very first visit.

---

## WHO USES THIS WEBSITE

- **People with a toothache or dental concern** — they need help fast and have no patience
- **Parents** booking appointments for their children
- **New patients** who found the clinic on Google and need to decide whether to trust it
- **Returning patients** who want to book a follow-up without calling
- Almost all users arrive on **mobile phones** — mobile experience is everything here

---

## WHAT TO KEEP (Strengths — Do Not Remove These)

- Full list of dental services offered — keep all of them, present them better
- Contact information (phone and location) — on every page, always visible
- The clinic name and professional domain — the brand is clean, keep it
- Focus on dentistry only — the niche focus is a strength, do not dilute it

---

## WHAT TO FIX (Weaknesses — These Must Be Solved in the Redesign)

### Fix 1 — Outdated Visual Design That Damages Trust
**Where to point on the current site:** Open the homepage — show the audience the
layout: old-style fonts, low-resolution images, elements that are misaligned or
inconsistently spaced. Make the point that this is the first thing a new patient
sees when they Google the clinic, and it needs to build confidence, not doubt.
**Where to point on the redesign:** Open the redesigned homepage — point to the
clean hero, the consistent typography, the professional imagery, the balanced spacing.
Ask: "Which version would you trust with your teeth?"

**Solution:** Full visual redesign — modern layout, consistent typography and spacing,
high-quality dental imagery throughout.

---

### Fix 2 — No Online Appointment Booking
**Where to point on the current site:** Navigate to the Services or Contact page —
show the audience that the only way to book is a phone number. Ask: what happens
if a patient sees a toothache at 9pm and wants to book for tomorrow morning?
They close the tab and find a clinic that lets them book online.
**Where to point on the redesign:** Point to the booking section on the homepage
and the dedicated Booking page — show the appointment type dropdown, the date and
time picker, the patient name and phone field, and the "Book My Appointment" button.
Show the confirmation message: "Thank you! We'll confirm within 2 hours."

**Solution:** A booking form with appointment type dropdown, date/time picker,
patient name and phone number, and a clear "Book My Appointment" submit button
with a post-submission confirmation message.

---

### Fix 3 — Poor Mobile Responsiveness
**Where to point on the current site:** Open the site on a phone or at 375px width —
show text overflowing its container, images not scaling, and the overall layout
breaking. This is the experience the majority of patients are having right now.
**Where to point on the redesign:** Open at the same mobile width — show the
hamburger menu working, all images contained, text sitting within the screen, and
buttons that are large enough to tap comfortably. Navigate to the booking form
and show how smoothly it works on a small screen.

**Solution:** Full mobile-first rebuild — hamburger navigation, scaled images,
minimum 16px text, all tap targets at least 48px tall.

---

### Fix 4 — No Clear Call-to-Action on the Homepage
**Where to point on the current site:** Look at the hero section — show that a
user landing on this page is not directed to do anything. There is no prominent
button, no clear next step. It is passive. Patients leave without acting.
**Where to point on the redesign:** Point to the two bold CTA buttons sitting
directly on the hero, visible without any scrolling — "Book an Appointment"
(primary, filled) and "Call Us Now" (secondary, outline, linked to the phone number).
The user knows exactly what to do the moment they arrive.

**Solution:** Two bold CTA buttons on the hero section — "Book an Appointment" and
"Call Us Now" — visible above the fold on every screen size.

---

### Fix 5 — No Patient Testimonials or Trust Signals
**Where to point on the current site:** Scroll the entire homepage — show that
there is not a single review, patient quote, star rating or any other signal that
real people have used and trusted this clinic. For a new patient, this is a red flag.
**Where to point on the redesign:** Point to the Testimonials section —
show 4 patient review cards, each with a first name, a short genuine-sounding quote,
and a 5-star rating. Explain that this section alone can be the difference between
a visitor booking or leaving.

**Solution:** Testimonials section on the homepage with at least 4 patient review
cards — name, short quote and star rating on each.

---

## DESIGN DIRECTION

### Colours
- **Primary:** Clean Teal — `#007A7A` (health, hygiene, calm — ideal for dental)
- **Secondary:** Crisp White — `#FFFFFF` (clinical cleanliness)
- **Accent:** Soft Sky Blue — `#E8F4F8` (gentle, friendly, non-threatening)
- **CTA Button:** Confident Navy — `#003F5C` (trust, clear action)
- **Text:** Deep Slate — `#1A2B3C`
- **Background:** Very light blue-white — `#F6FBFC`
- Do NOT use red — it is associated with pain and blood, wrong for a dental site
- Do NOT use generic purple gradients

### Typography
- **Headings:** Fraunces — warm, characterful serif; modern but human
- **Body:** Plus Jakarta Sans — clean, readable, friendly without being childish
- Minimum body size: 16px on all screens
- Do NOT use Inter, Arial or Times New Roman

### Tone & Feel
- **Reassuring and friendly** — many people fear the dentist; the site must reduce that anxiety
- **Clean and clinical** — cleanliness signals competence in healthcare
- **Approachable** — patients should feel comfortable, not intimidated

### Layout
- Hero: Full-width with a warm dental photo, bold headline "Your Smile Deserves the Best Care",
  one-line subheading, and two CTAs
- Section order: Hero → Services → Why Choose Us → Testimonials → Book Appointment → Contact → Footer
- Services: icon cards — one icon, service name, one-line description
- "Why Choose Us": 4 short benefit statements with icons
- Booking form: clean, centred, on a lightly tinted background to draw attention

---

## PAGES TO BUILD

1. **Homepage** — Hero, Services overview, Why Choose Us, Testimonials, Booking form, Footer
2. **Services Page** — Full list of treatments with icons and short descriptions
3. **Book Appointment Page** — Full booking form (see Fix 2)
4. **About Us Page** — Clinic story, dentist profile(s) with photo and credentials
5. **Contact Page** — Phone, location with map placeholder, WhatsApp button, enquiry form

---

## AGENT COMMANDS TO RUN (in order)

```
/impeccable teach
/impeccable craft
/audit homepage
/critique homepage
/polish homepage
/adapt mobile
/harden contact-form
/typeset
/layout
/polish all
```

---

## ANTI-PATTERNS TO AVOID

- No red or aggressive colours — the site must feel safe and calm
- No Inter, Arial or Times New Roman as the primary typeface
- No heavy image sliders or autoplay
- No homepage without a visible CTA above the fold
- No walls of text — short sentences, generous white space throughout
- No generic stock photos of people screaming in a dental chair

---

## OUTPUT EXPECTED

A complete, multi-page HTML/CSS website ready for developer deployment.
Mobile-first, fast-loading, warm in tone and trustworthy in appearance.
A patient visiting for the first time should feel:
*"This clinic looks professional. I feel comfortable. I want to book here."*
That reaction, on first load, is the definition of success for this project.
