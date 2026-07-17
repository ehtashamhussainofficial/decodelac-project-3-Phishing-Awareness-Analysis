# Corporate Phishing Defense Strategy & Blueprint
**Prepared for:** Executive Board & Security Leadership
**Classification:** Internal — Security Awareness Program
**Prepared by:** Office of the CISO
**Program Reference:** DecodeLabs Industrial Training — Project 3: Phishing Awareness Analysis

---

## Executive Summary

Phishing remains the single highest-frequency initial access vector in enterprise breach data, exploiting human trust rather than technical vulnerabilities. This blueprint delivers a three-tier defense-in-depth program:

1. **Section 1** — A non-technical, scannable checklist to raise baseline employee vigilance.
2. **Section 2** — A structured simulation and drill program to test and reinforce that vigilance under realistic conditions.
3. **Section 3** — A decision-tree incident response process so that every employee, regardless of technical skill, can triage a suspicious message in under five minutes.

Together these form a closed-loop system: **Educate → Test → Respond → Refine.**

---

# SECTION 1: THE 11-POINT CORE RED FLAG CHECKLIST
### *(Non-Technical Guide for All Employees)*

Each item below is scannable in under 15 seconds. Post this as a laminated desk card or intranet pinned article.

---

**1. Sender-Domain Mismatch (Friendly Name Spoofing)**
- **Definition:** The display name shows a trusted person/brand (e.g., "IT Helpdesk"), but the underlying email address is unrelated or external (e.g., `it-support@secure-mail247.net`).
- **Psychological Trigger:** Authority bias — people read the friendly name and subconsciously stop checking further.
- **Action Step:** Tap/hover the sender name to reveal the full email address before trusting any request in the message.

**2. Fake Forwarded Chains (Manually Injected "FW:" Blocks)**
- **Definition:** Attackers fabricate a fake email thread (copy-pasted headers, fake "From/To/Date" lines) to make a phishing message look like a legitimately forwarded internal conversation.
- **Psychological Trigger:** Social proof — if it "looks like" it already passed through colleagues, the recipient assumes it was pre-vetted.
- **Action Step:** Independently verify the original sender in the thread by checking your own inbox/sent history rather than trusting the pasted quote block.

**3. Browser-in-the-Browser (BitB) Attacks**
- **Definition:** A fake pop-up window (styled to look like a Microsoft/Google SSO login box) is actually rendered *inside* the webpage itself — it is not a real OS-level browser window.
- **Psychological Trigger:** Familiarity bias — the pixel-perfect replica of a trusted login screen disarms skepticism.
- **Action Step:** Try to drag the "pop-up" window outside the boundaries of the browser tab — a fake BitB window will not move past the browser's edge.

**4. Dangerous & Unusual Attachments (.iso, .js, .scr, HTML Smuggling)**
- **Definition:** Uncommon file types (disk images, script files, screensavers) or HTML files that reconstruct malware locally in the browser to bypass email attachment scanners.
- **Psychological Trigger:** Curiosity/urgency — filenames like "Invoice_Overdue.iso" prompt immediate opening without scrutiny.
- **Action Step:** Never open unexpected attachments with these extensions; forward the raw file to the security team for sandbox detonation instead.

**5. Out-of-Band Urgent Bypass Requests**
- **Definition:** Instructions demanding the recipient skip normal approval, procurement, or compliance workflows "just this once" due to an urgent exception.
- **Psychological Trigger:** Urgency + authority — the combination suppresses critical thinking and process adherence.
- **Action Step:** Treat any request to bypass standard process as an automatic red flag and confirm via a known, separate communication channel first.

**6. Out-of-Context Sensitive Information Prompts**
- **Definition:** A message unexpectedly asks for credentials, MFA codes, or one-time passcodes outside of a context where you initiated a login.
- **Psychological Trigger:** Compliance heuristic — being "asked nicely" by an apparent system or authority triggers automatic cooperation.
- **Action Step:** Never provide a password or MFA code in response to an inbound message; only enter credentials on a page you navigated to directly.

**7. Fake Activity Alerts**
- **Definition:** Unsolicited "suspicious sign-in" or "your account was accessed" notifications designed to provoke a panicked click on an embedded "Secure Your Account" link.
- **Psychological Trigger:** Fear/loss aversion — the implied threat to personal security overrides normal caution.
- **Action Step:** Ignore the embedded link and instead log in independently through the official app or bookmarked URL to check account activity.

**8. MFA Fatigue (Push Notification Bombardment)**
- **Definition:** An attacker who already has stolen credentials repeatedly triggers MFA push prompts, hoping the user approves one out of annoyance or confusion.
- **Psychological Trigger:** Cognitive fatigue — repeated interruption wears down resistance until a prompt is approved reflexively.
- **Action Step:** Always select "Deny," never "Approve," for any MFA prompt you did not personally initiate, and report repeated prompts immediately.

**9. Callback Scams / TOAD (Telephone-Oriented Attack Delivery)**
- **Definition:** A fake invoice or alert email instructs the recipient to call a provided phone number, where a live scammer social-engineers credentials or remote access over the phone.
- **Psychological Trigger:** Trust transfer — a human voice on the other end feels more credible and personal than a link, lowering guard further.
- **Action Step:** Never call a number provided inside a suspicious email; instead, look up the organization's number independently through official channels.

**10. Unsolicited QR Codes (Quishing)**
- **Definition:** A QR code embedded in an email, flyer, or physical poster redirects to a credential-harvesting site, bypassing email link scanners entirely since the URL is only visible after a phone scans it.
- **Psychological Trigger:** Low suspicion of physical/visual media — most users don't yet associate QR codes with phishing risk.
- **Action Step:** Preview the destination URL shown by your phone's camera app before tapping through, and avoid scanning QR codes from unverified physical postings.

**11. Deepfake Live-Meeting/Audio Fraud**
- **Definition:** AI-generated synthetic voice or video is used in a live call or video meeting to impersonate an executive and authorize a fraudulent transaction in real time.
- **Psychological Trigger:** Authority + immediacy — hearing/seeing a "real-time" superior issue a command bypasses the skepticism normally applied to written requests.
- **Action Step:** For any financial or credential request made via a live call/video, independently confirm through a pre-established secondary channel (e.g., a callback to a known number) before acting.

---

# SECTION 2: THE ENTERPRISE SIMULATION & DRILL PLAN

## Simulation Design Philosophy

Simulations must mirror real attacker tradecraft in *structure* while remaining ethically bounded in *content*. Each scenario below is built around one core red-flag category from Section 1, ensuring the testing program directly reinforces the awareness checklist.

## Scenario Matrix

| # | Target Department | Vector Type | Email Subject / Hook | Psychological Trigger | Subtle Technical "Tell" |
|---|---|---|---|---|---|
| 1 | Executive / Finance | BEC (Business Email Compromise) — "Quanta Computer"-style vendor exploit | *"URGENT: Updated Banking Details for Q3 Vendor Settlement — Action Required Today"* | Authority + urgency; impersonates a CFO/vendor requesting an off-cycle wire change | Reply-to address differs from the display sender; domain uses a lookalike TLD (e.g., `.co` instead of `.com`) |
| 2 | IT Support / Infrastructure | Fake SSO credential harvesting | *"Mandatory Password Reset — Single Sign-On Migration (Complete by 5 PM)"* | Compliance pressure combined with a hard deadline to reduce scrutiny | Login page is a Browser-in-the-Browser overlay; URL bar cannot be dragged outside the parent window |
| 3 | HR Department | Healthcare/benefits policy update | *"2026 Open Enrollment: Confirm Your Healthcare Elections by Friday"* | Personal financial/health stakes drive high open and click rates | Attachment is a `.html` file (HTML smuggling) disguised as a "benefits summary PDF" |
| 4 | General Operations | SaaS billing failure (e.g., ChatGPT/Enterprise tool) | *"Payment Declined — Your Team's AI Assistant License Will Be Suspended in 24 Hours"* | Loss aversion — fear of losing access to a daily-use productivity tool | Billing portal link resolves to a homoglyph domain (e.g., "chatgpt-billing.com" using a zero instead of "o") |
| 5 | Modern Vector (All Staff) | Quishing via physical office poster | Poster: *"Scan to Register for the New Employee Wellness Rewards Program"* | Novelty + low suspicion of physical signage; workplace context implies legitimacy | QR code redirects to a credential-harvesting page instead of the real intranet wellness portal; poster lacks official branding footer/security watermark |

## Ethical Rules of Engagement

**Do:**
- Obtain written executive and Legal/HR sign-off before every campaign wave.
- Cap simulation frequency to avoid alert fatigue (recommended: no more than one simulation per employee per month).
- Use grammatically correct, professionally written lure content — realistic attacks are well-written, and testing with sloppy grammar teaches employees the wrong signal.
- Anonymize failure-rate reporting at the individual level; report only aggregated department-level metrics to leadership.
- Immediately route "failed" clicks to a supportive, educational landing page — never a shaming message.
- Debrief each campaign with a short, blameless "what to look for next time" micro-training.

**Don't:**
- Don't reference real emotionally distressing events (e.g., real layoffs, real family emergencies, real medical crises) as lure pretexts.
- Don't simulate content that could cause genuine panic (e.g., fake active-shooter, fake termination notices, fake legal subpoenas).
- Don't target or name specific individual employees in a lure (no personal humiliation angles).
- Don't use simulation results in performance reviews or disciplinary action — this erodes trust in the entire security program.
- Don't run simulations during genuinely high-stress periods (layoffs, real security incidents, natural disasters affecting staff).

---

# SECTION 3: NON-EXPERT TRIAGE & INCIDENT RESPONSE FLOWCHART

## The Golden Rule: PAUSE → VERIFY → REPORT

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 1: PAUSE                                               │
│  - Notice the emotional trigger (fear, urgency, curiosity,   │
│    authority pressure).                                      │
│  - Apply the 5-Minute Rule: do nothing for 5 minutes.         │
│    Legitimate requests can always tolerate a short delay.     │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  STEP 2: VERIFY (Out-of-Band Validation)                     │
│  - Do NOT reply to, click, call numbers in, or scan codes     │
│    from the message itself.                                   │
│  - Independently look up the sender/organization's known      │
│    contact info (directory, official site, prior thread).     │
│  - Confirm the request through that separate channel.         │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  STEP 3: REPORT (Safely Flag to SOC)                          │
│  - Use the "Report Phishing" button in the email client       │
│    (preserves headers for SOC analysis automatically).        │
│  - If no button is available, forward as an ATTACHMENT         │
│    (not inline) to the security mailbox — never forward        │
│    the live message directly, which can re-trigger links       │
│    for other recipients.                                       │
│  - Do not delete the message until SOC confirms triage is      │
│    complete.                                                    │
└─────────────────────────────────────────────────────────────┘
```

## Triage Outcome Classification

| Outcome | Indicators | Action |
|---|---|---|
| **✅ SAFE** | Valid, matching sender domain; expected context (you initiated the interaction); no embedded credential requests; headers align with known infrastructure | **Close Incident** — no further action; optionally note as a false-positive for awareness metrics |
| **⚠️ SUSPICIOUS** | Mismatched display name vs. actual address; external-sender tags on an "internal-looking" email; unusual urgency but no direct credential/financial ask | **Warn & Watch** — SOC issues a caution notice to the recipient and monitors for related messages across the org |
| **🚨 MALICIOUS** | Confirmed homoglyph/lookalike domain; dangerous attachment type (.iso/.js/.scr/HTML smuggling); active credential-harvesting link; confirmed BEC financial request | **Block & Escalate** — SOC blocks sender/domain org-wide, quarantines related messages, initiates incident response, and notifies affected employee(s) directly |

---

## Closing Note for Board Presentation

This blueprint operationalizes phishing defense as a continuous cycle rather than a one-time training event. Recommended next steps for board approval:
1. Formal sign-off on the simulation cadence and Ethical Rules of Engagement (Section 2).
2. Integration of the PAUSE-VERIFY-REPORT flowchart (Section 3) into the official Incident Response Plan and new-hire onboarding.
3. Quarterly review of aggregated simulation metrics against real-world reported incident volume to measure program ROI.

---
*End of Document — DecodeLabs Project 3: Phishing Awareness Analysis*
