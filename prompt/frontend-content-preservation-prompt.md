# Prompt: Preserve All Existing Solfix Frontend Content

Use this brief when implementing, migrating, redesigning, or rebuilding the Solfix frontend. Preserve the existing product copy and content below. Treat the current frontend source as authoritative; this document is a content inventory and guardrail, not permission to invent new claims, remove fields, change business values, or replace the Solfix identity with a generic template.

The target may change framework or component structure, but retain the routes, wording, business facts, options, and user-facing behavior unless the product owner explicitly approves a content change. If an inconsistency is identified, call it out and keep it visible for review instead of silently changing a business rule.

For code-specific layout and API details, also read [`full-frontend.md`](./full-frontend.md). For the Next.js migration target, read [`nextjs-fullstack-secure-migration-prompt.md`](./nextjs-fullstack-secure-migration-prompt.md).

## Brand and document metadata

- Brand: **Solfix Tech Company**; wordmark: **SOLFIX**.
- Page title: **Solfix Tech Company | Electronics Repair Academy**
- Meta description: **Solfix Tech Company - Electronics Repair Academy in Kigali, Rwanda. Professional laptop, motherboard, and cellphone repair training.**
- Meta keywords: **laptop repair, motherboard repair, soldering, electronics, macbook repair, cellphone repair, repair academy, Rwanda**
- Existing logo source: `frontend/src/assets/sol_fix.png`; existing favicon source: `frontend/public/sol-fix.png`.
- Existing main font: **Inter**. Keep the visual identity professional, practical, and technology-focused.
- Existing public visual character: dark navbar/hero/footer, bright information sections, black/white/gray surfaces and typography, concise cards, repair/electronics imagery.
- Do not add made-up testimonials, instructor names, addresses, course tiers, accreditation, deadlines, guarantees, support channels, or performance statistics.

## Routes and shared navigation content

Keep these paths and their purpose:

- `/` — public homepage.
- `/register` — course registration.
- `/admin/login` — administrator sign-in.
- `/admin/dashboard` — protected applicant dashboard.

Public navigation labels:

- **Home**
- **Curriculum**
- **Benefits**
- **Register**
- When signed out: **Login**
- When signed in: account username/email, **Dashboard**, **Profile Settings**, **Logout**
- Mobile control accessible name: **Toggle menu**

Section links target the homepage curriculum and benefits sections. The Solfix logo/wordmark links to Home.

## Homepage content, in display order

### Hero

- Badge: **Limited Seats Available**
- Headline: **Electronic Devices Repair Training**
- Introductory copy: **Master board-level repair skills with hands-on training from industry experts. Learn to diagnose, troubleshoot, and repair laptops, MacBooks, and mobile devices at the component level.**
- Primary CTA: **Register Now** → `/register`
- Secondary CTA: **View Curriculum** → curriculum section
- Supporting highlights: **Hands-on Training** and **Certificate Included**
- Image alt text: **Electronics repair technician working on circuit board**

### Curriculum section

- Section heading: **What You Will Learn**
- Intro: **Comprehensive curriculum covering all aspects of board-level repair, from fundamentals to advanced techniques.**

Keep these four modules, topics, and descriptions:

1. **Hardware Fundamentals**
   - **Laptop disassembly & reassembly** — Master safe teardown techniques for all major brands
   - **Hardware diagnosis & troubleshooting** — Identify and fix hardware issues systematically
   - **Schematic reading & board analysis** — Read and understand complex circuit diagrams
2. **Power & Circuit Repair**
   - **Power systems & charging circuits** — Repair power delivery and charging problems
   - **Motherboard diagnostics & repair** — Component-level board repair techniques
   - **Peripheral circuits & port repair** — Fix USB, HDMI, and other connectivity ports
3. **Firmware & Software**
   - **BIOS / UEFI firmware recovery** — Flash and recover firmware safely
   - **Storage, RAM & data recovery** — Recover data from failed storage devices
   - **Advanced testing & quality control** — Professional testing and verification methods
4. **Advanced Techniques**
   - **Soldering basics & component rework** — Precision soldering and component replacement
   - **Display, GPU & video signal repair** — Fix screen and graphics output issues
   - **Thermal management & fan systems** — Solve overheating and cooling problems

Additional curriculum panel:

- Heading: **Real-world Repair Case Studies**
- Copy: **Learn from actual repair scenarios encountered in professional repair shops. Analyze real faults, diagnostic processes, and solutions used by experienced technicians.**

### Course offer

- Section heading: **Complete Training Package**
- Intro: **One comprehensive program covering laptop, MacBook, and mobile device repair at the board level.**
- Badge: **All-Inclusive Program**
- Course name: **Board Level Repair Masterclass**
- “What's Included” list:
  - Laptop disassembly & component-level repair
  - MacBook logic board diagnostics & repair
  - Mobile device motherboard repair
  - Schematic reading & circuit analysis
  - BIOS/UEFI programming & recovery
  - Precision soldering & rework techniques
- “Program Details”:
  - Duration — **3 Months Intensive**
  - Format — **Hands-on Practical**
  - Certification — **Official Certificate**
  - Support — **Lifetime Access**
- Price label: **Complete Training Fee**
- Price: **250,000 RWF**
- CTA: **Enroll Now** → `/register`

### Benefits section

- Section heading: **Why Choose Solfix?**
- Intro: **We provide more than just training — we build your career in electronics repair.**
- **Certificate after Training** — Receive an official certificate upon completion, validating your repair skills.
- **Unlimited Sit-ins** — Attend multiple sessions at no extra cost until you master the material.
- **Exclusive Group Support** — Join our private community for ongoing help and networking with peers.
- **Professional Mentors** — Learn directly from experienced repair technicians with years of field experience.
- **Hands-on Diagnostics** — Work with real faulty boards and devices to build practical skills.
- **Step-by-step Repair Guide** — Get comprehensive manuals and reference materials to take home.

### Free bonuses section

- Section heading: **Free Bonuses**
- Intro: **Enroll in the training program and receive these exclusive resources at no extra cost.**
- **Quick Reference Guide** — Pocket-sized troubleshooting reference for common faults and solutions.
- **Fault Finding Flowcharts** — Step-by-step diagnostic flowcharts for systematic problem-solving.
- **Tools & Equipment Guide** — Complete list of essential tools and how to use them effectively.
- **Component Identification Guide** — Visual guide to identify SMD components, ICs, and connectors.

### Payment options section

- Section heading: **Easy Payment Options**
- Intro: **We accept multiple payment methods to make your enrollment process smooth and convenient.**
- Payment names: **MTN Mobile Money**, **Airtel Money**, **Bank of Kigali**, **Equity Bank**
- Supporting note: **Flexible payment plans available — Contact us for details**

### Footer

- Brand label: **SOLFIX**
- Description: **Board Level Repair Academy - Training the next generation of professional laptop, motherboard, and cellphone repair technicians in Rwanda.**
- Social links and accessible names:
  - Facebook — `https://facebook.com/solfix`
  - Instagram — `https://instagram.com/solfix`
  - YouTube — `https://youtube.com/solfix`
  - WhatsApp — `https://wa.me/250788888888`
- Quick links heading: **Quick Links**
- Quick links: **Curriculum**, **Benefits**, **Register Now**
- Contact heading: **Contact Us**
- Location: **Kigali, Rwanda**
- Telephone display: **+250 788 888 888**; link: `tel:+250788888888`
- Email: **info@solfix.rw**; link: `mailto:info@solfix.rw`
- Copyright: **© {current year} Solfix Tech Company. All rights reserved.** The year is dynamic.

## Registration page content and form

### Intro and instructions

- Back link: **Back to Home**
- Page heading: **Course Registration**
- Intro: **Fill out the form below to reserve your spot in our next training session.**
- Submit button: **Submit Registration**
- Submission state: **Submitting...**
- Disclaimer: **By submitting, you agree to our terms and conditions. We will contact you within 24 hours.**

### Fields, labels, placeholders, options, and values

Keep field names and values stable for API/database mapping:

| Label | Field name | Required | Placeholder/options |
|---|---|---:|---|
| **Full Name** | `fullName` | Yes | `Enter your full name` |
| **Email Address** | `email` | Yes | `your@email.com` |
| **Facebook Name** | `facebookName` | No | `Your Facebook profile name` |
| **Present Work** | `presentWork` | No | `Current occupation` |
| **Present Address** | `presentAddress` | No | `Your current address` |
| **Mobile Contact Number** | `mobileNumber` | Yes | `078xxxxxxx` |
| **Desired Course** | `desiredCourse` | Yes | Initial `Select a course`; option value `boardlevel`, display `Board Level Repair Masterclass - 250,000 RWF` |
| **Training Format** | `trainingFormat` | Yes | Initial `Select format`; `fulltime` → `Full-time (In-person)`; `parttime` → `Part-time (Evenings)`; `weekend` → `Weekend Classes` |
| **Mode of Payment** | `paymentMode` | Yes | Initial `Select payment method`; `mtn` → `MTN Mobile Money`; `airtel` → `Airtel Money`; `bk` → `Bank of Kigali (BK)`; `equity` → `Equity Bank` |
| **Proof of Payment Upload** | `paymentProof` | No | `Click to upload payment receipt (PNG, JPG only)` |
| **Additional Notes** | `additionalNotes` | No | `Any questions or special requirements?` |

File picker accept values are PNG/JPEG (`image/png,image/jpeg,image/jpg`). Successful preview alt text is **Payment proof preview**. Upload confirmation text is **Image uploaded successfully**.

### Registration validation and feedback copy

Retain existing messages unless product owner approves wording changes:

- Full name: **Full name is required**
- Email required: **Email is required**
- Invalid email: **Please enter a valid email**
- Phone required: **Phone number is required**
- Phone invalid: **Enter 9 digits (e.g., 0788888888)**
- Course: **Please select a course**
- Format: **Please select training format**
- Payment: **Please select payment method**
- Unsupported proof type: **Only PNG, JPG allowed**
- Generic submission fallback: **Failed to submit registration. Please check your connection and try again.**
- Button pending label: **Submitting...**
- Success title: **Registration Successful!**
- Success copy: **Thank you for registering with Solfix Tech Company. We have received your application and will contact you within 24 hours.**
- Success action: **Done**

Known source inconsistency to preserve for review: phone validation accepts exactly nine digits after removing non-digits, while the current placeholder and example show `078...` ten-character local numbers and the input has `maxLength={9}`. Do not silently rewrite the phone-number policy while migrating; align the visible copy and accepted format only after explicitly selecting and documenting the intended representation.

## Admin sign-in content

- Brand image alt text: **Solfix**
- Heading: **Admin Portal**
- Intro: **Sign in to access your dashboard**
- Identifier label: **Email, Phone or Username**
- Identifier placeholder: **Enter your email, phone, or username**
- Password label: **Password**
- Password placeholder: **Enter your password**
- Password toggle accessible names: **Show password** / **Hide password**
- Submit label: **Sign In**
- Pending label: **Signing in...**
- Fallback error: **An error occurred during login. Please check your credentials and try again.**
- Footer note: **Solfix Admin Panel - Authorized Access Only**

## Admin navigation and dashboard content

### Admin account menu

- Dashboard navigation: **Dashboard**
- Account/menu item: **Profile Settings**
- Sign out: **Logout**
- The signed-in identity shows username and email where available.

### Loading and header

- Loading label: **Loading workspace...**
- Product label: **Solfix Admin**
- Header shows the current administrator username.
- Controls: **Settings** and **Logout** (icon controls must have accessible names).

### Summary metrics

Keep these four primary cards:

- **Total Applicants**
- **Pending**
- **Approved**
- **Rejected**

### Applicant toolbar and table

- Search placeholder: **Search by name, email, or phone...**
- Filter options: **All Status**, **Pending**, **Approved**, **Rejected**
- Export action: **Export Excel**
- Refresh action: **Refresh**
- Table columns: **Name**, **Email**, **Phone**, **Course**, **Status**, **Actions**
- Empty state: **No applicants found. Share the registration form to collect applications.**
- Applicant actions: **View Details**, status selection, **Delete**
- Supported status values/labels: `pending` / **Pending**, `approved` / **Approved**, `rejected` / **Rejected**
- Delete confirmation: **Are you sure you want to delete this applicant?**

### Applicant details

- Dialog heading: **Applicant Information**
- Payment image section: **Proof of Payment**
- Field labels: **Full Name**, **Email Address**, **Phone Number**, **Facebook Name**, **Present Work**, **Present Address**, **Desired Course**, **Training Format**, **Payment Mode**, **Current Status**, **Additional Notes**, **Submitted At**
- Missing Facebook/work/address value: **Not provided**
- Missing course/format/payment value: **Not specified**
- Payment image alt text: **Payment proof**
- Close action: **Close**

### Admin settings

- Dialog heading: **Admin Settings**
- Fields: **Email**, **Phone**, **Username**, **Current Password**, **New Password (optional)**, **Confirm New Password**
- Placeholders: **Enter current password**, **Enter new password**, **Confirm new password**
- Client validation: **Passwords do not match**
- Actions: **Cancel**, **Save Changes**
- Success feedback comes from the server (`Admin credentials updated successfully` in the current backend).
- Generic failure fallback: **Failed to update settings**

## Content assets and usage rules

The current frontend uses the imported Solfix logo in the navbar, registration page, admin login, footer, and timed loading overlay; the favicon is a separate public image. Public marketing cards use electronics-repair imagery and payment-provider logos. Reuse the current source asset references when migrating; do not replace branded marks with generated lookalikes or use unrelated stock images.

The current image alt text includes:

- Hero: **Electronics repair technician working on circuit board**
- Curriculum cards: each module's category name.
- Course card: **Board Level Repair Training**
- Benefit cards: each benefit title.
- Bonus cards: each bonus title.
- Payment logos: each provider name.
- Logo images: **Solfix**

Keep image descriptions accurate to the image and avoid repeating decorative imagery in screen-reader output when it adds no information. Preserve lazy-loading/optimized loading for below-the-fold imagery.

## Content implementation rules

1. Keep all copy, prices, contact details, field keys, option values, and status values exactly as listed unless a deliberate approved content change is made.
2. Do not treat promotional copy as a technical guarantee beyond the words currently displayed. Do not add new claims about automatic payment verification, automatic email, job placement, accreditation, or live support.
3. Keep dynamic data dynamic: username, applicant data, server error/success messages, submission timestamps, and copyright year must not be hard-coded as sample values.
4. Keep public-facing copy separate from admin labels and data values; never expose applicant or admin records on public pages.
5. Do not omit error, empty, loading, submitting, success, or confirmation states when reproducing a page.
6. Preserve mobile and desktop navigation labels and behavior, including return-to-section links from non-home routes.
7. If wording must change for accessibility, legal accuracy, or a confirmed product decision, list the exact before/after copy and reason in the implementation handoff.
8. Before finishing, compare every route and UI state against this inventory and the current source. Report any intentionally changed or unavailable content instead of silently dropping it.
