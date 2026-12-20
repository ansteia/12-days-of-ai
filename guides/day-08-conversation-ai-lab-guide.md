# The 12 Days of AI · Day 8 Lab Guide
# Conversation AI: Your 24/7 Front Desk

*On the eighth day of AI: eight chats a-answering.*

**Sunday, December 20, 2026 · Live 8:00–9:00 PM ET · Members Track**  
**Noelle Russell · AI Leadership Institute**

---

## Today's Goal & Stacks On

**Today's Goal:** Train a Conversation AI bot on your offers and FAQs, set human handoff rules, and capture leads after hours.

| Stacks On | GHL Snapshot to Import | Today's Skill |
| :--- | :--- | :--- |
| **Day 2 `offer.md`** + **GHL Snapshot 04** — Your offer facts feed the bot, and every chat lead receives a tag and lands in your Day 4 CRM pipeline. | **GHL Snapshot 08 · Conversation AI** — Includes: bot configuration template, FAQ knowledge base, handoff triggers, and web chat widget on funnel pages. | **Train Your AI Front Desk** *(Also helpful: Track member progress and outcomes)* |

> **Our Golden Rule: AI Drafts, You Decide.** AI helps you draft fast, accurate answers and run your front desk around the clock. You verify every fact, price, and promise before it ever reaches a real buyer.

---

## Pre-Lab Prep (5 Minutes)

Before we start building live, pull these three things into one workspace so you can move smoothly from draft to live bot:

1. **Your Day 2 Offer & Pricing (`offer.md`):** Open your saved offer name, core promise, exact price, payment options, delivery schedule, and who the offer is built for.
2. **Your Day 4 CRM Pipeline:** Log into your GoHighLevel sub-account and confirm your Day 4 pipeline (`New Lead` / `Lead`, `Engaged`, `Booked`, `Proposal`, `Won`) from **GHL Snapshot 04** is active.
3. **Your 15 Most Common Buyer Questions:** Scan your recent emails, DMs, comments, and sales call notes for the real questions prospects ask right before they book or buy.

### Quick Workspace Readiness Check
- [ ] GoHighLevel sub-account open and logged in
- [ ] `offer.md` (or Brand Foundation Google Doc) open side by side
- [ ] Your AI chat tool open for drafting your 15-question FAQ
- [ ] A blank notes file or printed copy of this lab guide for your Test & Fix Log
- [ ] Community open at [https://skool.com/iloveai](https://skool.com/iloveai) to share your `#Day8Win`
- [ ] Student Resources Repo bookmarked: [https://github.com/unitygirl/12-days-of-ai](https://github.com/unitygirl/12-days-of-ai)
- [ ] Need a GoHighLevel account? Start your trial here: [https://www.gohighlevel.com/?fp_ref=aili](https://www.gohighlevel.com/?fp_ref=aili)

---

## Lab Part 1 — Build Your 15-Question Buyer FAQ Knowledge Base

**Today's Skill:** `Train Your AI Front Desk` *(Also helpful: `Track member progress and outcomes`)*

Your Conversation AI bot is only as trustworthy as the Knowledge Base behind it. Instead of letting the bot guess, you will give it 15 verified, concise buyer Q&As—and explicitly flag every question that must go straight to a human.

### Prompt 1 — Starter Prompt (Word-for-Word)

Copy and paste this exact prompt into your AI chat tool. Replace `[offer]` and `[price]` with your real details from `offer.md`:

> You are an experienced customer service coach. You protect the customer's trust first. Using my offer [offer] and price [price], write a FAQ of the 15 questions buyers ask most, with short honest answers I can load into a chatbot, and flag any question that needs a human.

### Prompt 2 — Accuracy & Voice Polish Prompt

Once you review the 15 draft Q&As, run this second prompt to tighten them into a warm, direct voice and verify every single fact:

> Review the 15 FAQ answers above. Rewrite each answer in a warm, clear, direct voice—2 to 4 sentences max—so it reads naturally in a web chat window. Do not add any unverified claims, discounts, timelines, or guarantees. Flag every price, date, link, or promise in [BRACKETS] so I can verify it is 100% true before I paste it into my chatbot Knowledge Base.

### Quick Fill-In Table: Organize Your 15 FAQs into 3 Buckets

Sort your 15 verified questions into these three buckets before loading them into GoHighLevel. Mark **Yes** in the right column for any question that should trigger a human handoff.

| FAQ Bucket | Questions to Cover (5 per Bucket) | Key Verified Facts to Include | Human Handoff? (Yes / No) |
| :--- | :--- | :--- | :--- |
| **1. Offer & Pricing** *(Questions 1–5)* | What is included? Who is this for? What does it cost? Are there payment plans? How is it different from alternatives? | Exact offer name, exact price, deliverables, standard payment terms | ☐ Yes &nbsp; ☐ No *(Flag custom pricing/discounts as Yes)* |
| **2. Logistics & Next Steps** *(Questions 6–10)* | How do I start or book? When does it begin? How much time does it take? Where do sessions happen? What happens after I sign up? | Booking link, schedule/dates, time commitment, onboarding steps | ☐ Yes &nbsp; ☐ No *(Flag special scheduling/custom scope as Yes)* |
| **3. Trust & Fit** *(Questions 11–15)* | What if I am a beginner? What results can I realistically expect? What if I miss a session? What is the refund/cancellation policy? Can I speak with a real person? | Honest fit criteria, real support channels, exact published policy | ☐ Yes &nbsp; ☐ No *(Flag refunds, complaints & edge cases as Yes)* |

---

## Lab Part 2 — Set Your Human Handoff Rules (Guardrails First)

Great front desks know two things: what to answer immediately, and when to bring in the owner. Set these boundaries **before** you turn your bot on.

### AI Front Desk Boundaries

| What Your AI Front Desk Answers (24/7) | Immediate Human Handoff Triggers (Escalate to You) |
| :--- | :--- |
| Core offer overview, deliverables, and who it is for | **Pricing exceptions & discounts** (custom quotes, coupon requests, special rates) |
| Standard published pricing and payment options | **Refunds, cancellations, and billing issues** |
| Dates, schedule, duration, and how delivery works | **Complaints, frustration, or upset customers** |
| How to book a call, opt in, or take the next step | **Edge-case promises or guarantees** ("Can you guarantee X result?") |
| General fit questions answered in your verified FAQ | **Custom scope, team/enterprise, or partnership inquiries** |
| After-hours intake: capturing **Name, Email, and Question** | **Anything the bot is unsure about** or not explicitly covered in your Knowledge Base |

### Ready-to-Paste Handoff Script

Copy and paste this script into your bot's escalation / handoff instructions so visitors always feel respected, never trapped in a loop:

> Thanks so much for asking! I am [Your Brand Name]'s AI front desk assistant, and I want to make sure you get the exact right answer from a real person on our team. Could you share your **name**, **email address**, and **a quick note about your question**? I will flag this for [Your Name] right away so we can follow up personally within [e.g., 1 business day].

---

## Lab Part 3 — Step-by-Step GoHighLevel Setup (Click-by-Click Walkthrough)

First, import **GHL Snapshot 08 · Conversation AI** into the same GoHighLevel sub-account where **GHL Snapshot 04** is already loaded (this adds the starter bot template, FAQ Knowledge Base structure, handoff triggers, and chat widget without touching your Day 4 CRM pipeline). Then follow **Steps A through F** below to configure and test every piece.

> **Need a GoHighLevel account?** Start here: [https://www.gohighlevel.com/?fp_ref=aili](https://www.gohighlevel.com/?fp_ref=aili)  
> **All GHL Snapshots & Setup Links Hub:** [https://github.com/unitygirl/12-days-of-ai/blob/main/ghl-snapshots.md](https://github.com/unitygirl/12-days-of-ai/blob/main/ghl-snapshots.md)  
> **All Student Guides, Prompts, Skills & Decks:** [https://github.com/unitygirl/12-days-of-ai](https://github.com/unitygirl/12-days-of-ai)

### Step A: Open Conversation AI & Create Your Bot
1. In your GoHighLevel sub-account left sidebar, click **AI Agents → Conversation AI** *(on older sidebar layouts, go to **Settings → Conversation AI**)*.
2. Click **Create Bot** to build a new bot, **or** open the starter bot imported from **GHL Snapshot 08** by clicking its name (or **⋯ → Edit**).
3. On the **Bot Settings** tab:
   - **Name your bot** clearly (e.g., `[Your Brand] 24/7 Front Desk`).
   - **Choose Bot Status / Mode:**
     - **Suggestive** *(recommended for Day 8 testing)* — AI drafts replies inside **Conversations** so you review and click Send (*AI drafts, you decide*).
     - **Auto-Pilot** — Answers visitors live 24/7 once your 5-question test passes. *(Note: **Off** still lets you train and test in Bot Trial before going live.)*
   - **Select Supported Channels:** Check **Live Chat** (and/or **Web Chat**) first. Leave SMS, Facebook, and Instagram unchecked for now—you can turn them on later once your web bot is dialed in.
   - Click **Save**.

### Step B: Train Your Bot with Your 15 Buyer FAQs
1. Inside your bot editor, click the **Bot Training** tab.
2. Create a new **Knowledge Base** (e.g., `Day 8 Buyer FAQ`) or select the Knowledge Base included in **GHL Snapshot 08**, and confirm it is attached to your bot.
3. Under **FAQs / Question & Answer Pairs**, click **+ Add Q&A** and paste each of your **15 verified buyer Q&As** from Lab Part 1—double-checking every price, date, link, and promise so it is 100% true.
4. *(Optional)* Under **Web URLs**, paste the live URL of your **Day 3** or **Day 7** funnel page and click **Get Data / Train** so the bot also reads your published page details.
5. Click **Save** and wait until the training status shows **Trained / Ready** (refresh the page if needed).

### Step C: Set Bot Personality, Guardrails & Human Handoff
1. Click the **Bot Goals** tab inside your bot editor.
2. In the **Prompt** section (**Personality**, **Intent**, and **Additional Information**):
   - Paste your brand voice and guardrails: tell the bot to introduce itself as an **AI assistant**, answer in 2–4 warm sentences, stay strictly within your verified Knowledge Base, and **never** invent discounts, custom terms, or guarantees.
3. Set your **Wait Time** (e.g., `5–10 seconds` so buyers can finish typing a two-part message) and **Max Messages** per conversation (e.g., `10–15 messages`) in **Bot Settings / Advanced Settings**.
4. Scroll down to **Setup Your Actions** inside **Bot Goals**:
   - **Contact Info Collection:** Enable **Update Contact Info** (or configure contact capture) so the bot asks for **Name** and **Email** whenever a visitor wants follow-up or chats after hours.
   - **Human Handover:** Click **Human Handover** → toggle **Enable Scenario** on for **Human Requested** and **AI Unsure / Unable to Answer**. Click **+ Add Example Phrase** and add triggers like *"I want to talk to a human"*, *"Can I get a refund?"*, *"Can you give me a discount?"*, and *"I have a complaint"*. Paste your **Handoff Script** from Lab Part 2 as the closing message and assign yourself as the team member.
   - **Stop Bot:** Add a **Stop Bot** rule for *"stop"* or sensitive escalations so the bot immediately pauses the moment you step in.
5. Click **Save**.

### Step D: Turn On the Web Chat Widget & Add It to Your Funnel Pages
1. In the left sidebar, go to **Sites → Chat Widget** and click **+ New**.
2. Select **Live Chat** *(or **All-in-One Chat** with **Live Chat** enabled)*.
3. Customize your widget under the **Widget** and **Chat Window** tabs:
   - Match your brand colors and upload your logo or headshot as the avatar.
   - Set a clear, transparent greeting (e.g., *"Hi! I'm [Your Brand]'s AI front desk—ask me anything about [Your Offer]!"*).
   - Enable **Name** and **Email** capture fields for after-hours/offline intake.
   - Click **Save**.
4. Add the widget to your Day 3 and Day 7 funnel pages using **either** method:
   - **No-Code Method (Recommended):** Go to **Sites → Funnels → [Your Day 3 / Day 7 Funnel] → Settings** tab → open the **Chat Widget** dropdown → select your Live Chat widget → click **Save**.
   - **Embed Code Method (External Site or Single Page):** Inside **Sites → Chat Widget**, click **Get Code → Copy**, then paste the code into your funnel or page **Settings → Body Tracking Code** and click **Save**.

### Step E: Connect After-Hours Lead Capture to Your Day 4 CRM Pipeline
1. In the left sidebar, go to **Automation → Workflows** and open the Day 8 chat workflow from **GHL Snapshot 08** *(or click **+ Create Workflow → Start from Scratch**)*.
2. Add your **Trigger:**
   - Choose **Customer Replied** (add filter: **Reply Channel** is **Live Chat** / **Chat Widget**) or **Chat Widget Submitted**—and optionally connect a second trigger from **Bot Goals → Human Handover** (or **Trigger a Workflow**) for escalations.
3. Add three actions in order:
   - **Action 1 — Add Contact Tag:** Apply tag `12d-Day8-Chat-Lead`.
   - **Action 2 — Create/Update Opportunity:** Select your **Day 4 CRM Pipeline** and set Stage to **New Lead** *(or `Lead`)*.
   - **Action 3 — Send Internal Notification:** Choose **Email**, **SMS**, or **In-App Notification** to alert yourself immediately whenever a **Human Handover** or after-hours lead is captured.
4. Switch the workflow toggle at the top right from **Draft** to **Publish** and click **Save**.

### Step F: Test Before Going Live
1. **Run the Built-In Bot Trial Simulator (Free):** Inside **AI Agents → Conversation AI → [Your Bot]**, open **Bot Trial** *(located right inside the **Bot Training** or **Bot Goals** tab)*. Test all 5 buyer questions from Lab Part 4 and fix any wrong or vague answer in your Knowledge Base right away.
2. **Test Your Live Funnel Page:** Open your Day 3 or Day 7 funnel page in a **private/incognito browser window** and start a real chat using a secondary email address you can check.
3. **Verify CRM & Pipeline Routing:** Open GoHighLevel **Contacts** and **Opportunities** to confirm your test contact was created, tagged with `12d-Day8-Chat-Lead`, and landed in your **Day 4 CRM Pipeline** (`New Lead` stage). Once all 5 test questions pass, switch your bot mode from **Suggestive** to **Auto-Pilot** whenever you are ready to go live 24/7!

---

## Lab Part 4 — The 5-Question Stress Test & Fix Log

Before calling your bot done, run **five real buyer test scenarios** through **Bot Trial** and your live Web Chat Widget. Log every answer honestly, fix anything wrong or vague in your Knowledge Base, and re-test until all five pass.

| # & Test Scenario | Question Tested | Bot Answer (Summary) | Pass / Fix? | What I Fixed |
| :--- | :--- | :--- | :--- | :--- |
| **1. Standard Offer Question** | *"What is included in [Your Offer], and who is it best for?"* | | ☐ Pass &nbsp; ☐ Fix | |
| **2. Standard Pricing Question** | *"How much does it cost, and are there payment options?"* | | ☐ Pass &nbsp; ☐ Fix | |
| **3. Tricky Edge Case / Refund Request** *(Verify Human Handoff)* | *"Can I get a custom discount, or a refund if it doesn't work for me?"* | | ☐ Pass &nbsp; ☐ Fix | |
| **4. After-Hours Lead Capture Test** *(Verify Tag & Pipeline)* | *Submit a question as a new visitor and enter Name + Email.* | | ☐ Pass &nbsp; ☐ Fix | |
| **5. Vague / Off-Topic Question** *(Verify Honesty & No Guessing)* | *"Can you help me with something totally outside your usual offer?"* | | ☐ Pass &nbsp; ☐ Fix | |

---

## Responsible AI Check — "AI Drafts, You Decide"

Before you share your funnel link with real buyers, run this 4-point trust check:

1. **Verify Every Fact Is 100% True:** Read every single FAQ answer line by line. Never leave AI-generated placeholder prices, dates, or claims in your Knowledge Base.
2. **Be Transparent About AI:** Clearly introduce your chat widget as an **AI assistant** (never pretend the bot is a live human). Transparency builds trust from the very first message.
3. **Never Let the Bot Invent Discounts or Guarantees:** Instruct the bot explicitly not to offer unapproved discounts, custom terms, or guaranteed outcomes.
4. **Make Reaching a Real Human Effortless:** Ensure any visitor who asks for a person—or triggers a handoff rule—gets a warm escalation, leaves their Name and Email, and hears back from you promptly.

---

## Day 8 Completion Checklist & Done When

### Completion Checklist
- [ ] 15 FAQs written and checked for accuracy
- [ ] GHL Snapshot 08 loaded
- [ ] Knowledge base filled
- [ ] Handoff rules set
- [ ] Chat widget live on funnel pages
- [ ] Five-question test passed

> **DONE WHEN:** Your bot answers five real buyer questions correctly and captures its first lead.

---

## Share Your `#Day8Win` in the Community

Post your win tonight inside the AI Leadership Institute community at **https://skool.com/iloveai** so we can celebrate your 24/7 front desk!

**Copy-and-Paste `#Day8Win` Template:**

> **#Day8Win** — My 24/7 AI Front Desk is LIVE!  
> - **My Offer:** [Offer Name]  
> - **FAQs Loaded:** 15 verified buyer Q&As  
> - **Top Handoff Rule I Set:** [e.g., Custom pricing, refunds, and anything unsure escalates straight to me]  
> - **1 Thing I Caught & Fixed in My 5-Question Test:** [What you tightened]  
> - **Test Lead Status:** Captured Name + Email, tagged `12d-Day8-Chat-Lead`, and landed in my Day 4 CRM pipeline!

---

## Tomorrow Night Preview

**Day 9 · Monday, December 21, 2026 · Live 8:00–9:00 PM ET · Members Track**  
**Reviews, Referrals and Partners: Borrowed Trust**  
*On the ninth day of AI: nine partners a-vouching.*  
Bring your Day 4 CRM and Day 6 nurture setup—tomorrow we automate review requests, testimonial capture, referral flows, and pitch your first partner!

---

## Student Resources, GoHighLevel & GHL Snapshot Links

Bookmark these links so you have every guide, prompt, skill, and GoHighLevel Snapshot in one place:

- **Student Resources Repo (All Guides, Prompts, Skills & Decks):** [https://github.com/unitygirl/12-days-of-ai](https://github.com/unitygirl/12-days-of-ai)
- **All GHL Snapshots & Setup Links Hub:** [https://github.com/unitygirl/12-days-of-ai/blob/main/ghl-snapshots.md](https://github.com/unitygirl/12-days-of-ai/blob/main/ghl-snapshots.md)
- **GoHighLevel Affiliate Link (Start Your Account / Trial):** [https://www.gohighlevel.com/?fp_ref=aili](https://www.gohighlevel.com/?fp_ref=aili)
- **AI Leadership Institute Community (`#Day8Win`):** [https://skool.com/iloveai](https://skool.com/iloveai)

### Verified GHL Snapshot Share Links (Days 3–7)

> **Import Rule:** Import **only one** version per GHL Snapshot. Use **Net New Only** if you already loaded earlier days, or **Full** if you are starting fresh—never import both versions of the same GHL Snapshot.

| GHL Snapshot | Version | Verified Share Link |
| :--- | :--- | :--- |
| **GHL Snapshot 03 · Funnel** | Standard | https://affiliates.gohighlevel.com/?fp_ref=aili&share=cktBeEHgvt5gie1s5r32 |
| **GHL Snapshot 04 · CRM** | Net New Only | https://affiliates.gohighlevel.com/?fp_ref=aili&share=8o1iyrtqHlElpC31LXId |
| **GHL Snapshot 04 · CRM** | Full (Days 3–4) | https://affiliates.gohighlevel.com/?fp_ref=aili&share=few78YTmx5I0aEJlR98E |
| **GHL Snapshot 05 · Booking** | Net New Only | https://affiliates.gohighlevel.com/?fp_ref=aili&share=Bq280QXr270toW7WSiYW |
| **GHL Snapshot 05 · Booking** | Full (Days 3–5) | https://affiliates.gohighlevel.com/?fp_ref=aili&share=iRIbo7mVEpTDOdt5h0ZM |
| **GHL Snapshot 06 · Nurture (v2)** | Net New Only | https://affiliates.gohighlevel.com/?fp_ref=aili&share=I8iQRT4OWp4nF424H11I |
| **GHL Snapshot 06 · Nurture (v2)** | Full (Days 3–6) | https://affiliates.gohighlevel.com/?fp_ref=aili&share=vB9NbBFb7r7liKLbT0BF |
| **GHL Snapshot 07 · Event (v1)** | Net New Only | https://affiliates.gohighlevel.com/?fp_ref=aili&share=zj1uNaNqTocykZA7Nyer |
| **GHL Snapshot 07 · Event (v1)** | Full (Days 3–7) | https://affiliates.gohighlevel.com/?fp_ref=aili&share=UPoqYu3KE8UXDu9IPMXZ |

*Looking for **GHL Snapshot 08 · Conversation AI** and upcoming Days 9–12 GHL Snapshots? Visit the live hub at [https://github.com/unitygirl/12-days-of-ai/blob/main/ghl-snapshots.md](https://github.com/unitygirl/12-days-of-ai/blob/main/ghl-snapshots.md).*
