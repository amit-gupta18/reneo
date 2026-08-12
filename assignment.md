# Reneo — Full-Stack Web & Mobile Internship
## Technical Assessment — Candidate Brief

**Role:** Full-Stack Web & Mobile Developer Intern
**Target stack:** React / TypeScript / Supabase / Agora
**Effort:** ~8 hours of work — 7 calendar days to return it
**Deliverables:** GitHub repository + deployed URL + README + demo accounts + short video

---

## Context

Reneo is a commerce platform for solo entrepreneurs in Africa. It brings commerce, content, payments and communication into a single environment rather than a stack of disconnected tools.

One of its features is live commerce: a seller goes live to present a product, customers watch, chat, and buy without leaving the stream.

Your assignment is to build a working slice of that.

---

## Mission — "Reneo Live"

A seller creates a live session to present one of their products. Customers join the stream, watch, chat with the seller, view the product and add it to their cart.

**How this is scored:** correctness and security matter more than feature count. A smaller app that is properly secured, honestly documented and actually deployed beats a larger one with an open database. Read the scoring table at the end before you start building.

---

## Scope

The work is split into a mandatory core, an optional layer, and written answers. Build the core first and completely. Do not start the optional layer until the core works end to end.

Eight hours is a cap, not a target. Submitting an incomplete core with a README that explains what is missing and why is a legitimate submission, and scores better than a broken attempt at everything.

---

## PART A — Core (mandatory)

### A1. Authentication and roles
Supabase Auth. Sign up, sign in, sign out. Two roles: Seller and Customer. Application behaviour depends on the role.

### A2. User profile
A profile table in Supabase with at minimum: id, name, avatar, role, created_at. Set up the relationship to the authenticated user correctly.

### A3. Product creation (Seller)
Name, description, price, image, stock, status. Stored in Supabase; image in Supabase Storage. The seller can then see the list of their own products.

### A4. Live session (Seller)
The seller picks one of their products and clicks GO LIVE. The session record holds at minimum: `live_id`, `host_id`, `product_id`, `status`, `created_at` — where status is `scheduled`, `live` or `ended`.

### A5. Agora live video
- Seller: camera + microphone, start live
- Customer: join live, watch

The customer must not automatically publish their own stream. We want to see that you understand the difference between a host/broadcaster and an audience/viewer role, and that you have configured it deliberately.

Seller controls, at minimum: mute/unmute, camera on/off, switch camera where relevant, full screen, end live. Ending the live must persist the status change to the backend.

### A6. Live commerce view (Customer)
While watching, the customer sees: a live indicator, the video, the seller's name, the viewer count, and the product currently being presented — image, name, price, stock — with View product and Add to cart.

The customer must be able to look at the product without losing the live session. How you achieve that is your decision, and we will ask you to justify it.

### A7. Real-time chat
A customer writes a message; the seller and the other customers see it. Supabase Realtime, or another solution you justify in the README. Each message carries at least: user, message, timestamp.

### A8. Cart
Add the product, change the quantity, remove it, see the total. No real payment is required.

### A9. Responsive web and mobile
The application must be genuinely usable on desktop and on a smartphone. Two codebases are not expected — but the live experience must be adapted to both screen sizes, not merely reflowed.

### A10. Security — read this twice
This section eliminates more candidates than any other.

- Row Level Security must be enabled, with policies that prevent a seller from reading or modifying another seller's products. Include your policies in the repository.
- No secrets in the repository or in the frontend bundle. Agora credentials in particular.
- Agora tokens must be generated server-side. If you did not have time to implement it, say so in the README and describe precisely how you would.

Your README must answer:
> What stops a user from editing the ID in a request and deleting another seller's product?

A hidden button is not an access control.

### A11. Error handling
Handle at minimum: camera permission denied, microphone unavailable, Agora connection failure, live already ended, product not found, expired user session, network interruption.

The user must get a message they can act on — not a white screen or a console error.

### A12. Architecture diagram
A simple diagram in the README showing your components and how they relate — client, auth, database, storage, realtime, media. Any format, including ASCII. Explain and defend your choices; there is no architecture we are expecting you to reproduce.

---

## PART B — Optional (only once Part A is complete)

These earn extra credit and never penalise a candidate who delivered a clean, complete core instead. Pick what interests you:

live recording · real-time viewer count · multiple products in one live · switching the featured product without interrupting the stream · emoji reactions · automatic reconnection · unit or integration tests · PWA · outstanding mobile experience · error monitoring

---

## PART C — Written (in the README, ~30 min)

1. Which part of this would break first if 500 customers joined the same live? What would you change?
2. What did you not have time to do, and what would you do next with two more days?
3. Where did you use a library or an AI assistant to do something you would not have been able to write yourself, and what did you learn about it afterwards?

Question 3 is asked in good faith. An honest answer costs you nothing; a discovered omission costs you the process.

---

## Deliverables

1. GitHub repository with real commit history — not a single initial commit.
2. README.md covering: setup, environment variables, Supabase schema, RLS policies, architecture, technical choices, known limitations, and your Part C answers.
3. A deployed URL we can test.
4. Demo accounts: one Seller, one Customer.
5. A 3 to 5 minute video showing: login → create product → go live → a second user joins → chat → product → cart → end live. Unpolished is fine; two devices side by side is ideal.

---

## Ground rules

- You may use AI assistants and libraries. You must be able to explain every line you submit — the follow-up session is a code walkthrough, and we will pick the file.
- Test on a real phone, not only in the browser's device emulator.
- If something here is ambiguous, decide, note the assumption in your README, and move on.

---

## Follow-up session (shortlisted candidates)

45 minutes, screen shared: a code walkthrough, a short live exercise on something you have not seen, and your questions for us.

---

## Scoring — 100 points

| Criterion | Points |
|---|---|
| Agora live video (host/audience roles, controls, lifecycle) | 20 |
| Supabase — database, auth, schema design | 15 |
| React / TypeScript | 15 |
| Security — RLS, token handling, secrets | 15 |
| Live commerce integration | 10 |
| Realtime chat | 10 |
| Error handling | 5 |
| Responsive web & mobile | 5 |
| Documentation, honesty about limitations, Git history | 5 |
| **Optional layer (Part B)** | up to **+10 bonus** |

Note that security is weighted alongside the features themselves. An application where any user can modify another seller's data is not a working application, however good it looks.

---

## Company / Role context (from Internshala listing)

**Role:** Full-Stack Web & Mobile Developer – React/TypeScript/Supabase/Agora
**Company:** DAEL SOLAR INTERNATIONAL (Madrid, Spain)
**Mode:** Work from home
**Start date:** Immediately
**Duration:** 3 Months
**Stipend:** $325 - 500/month (Incentive pay: $75 - 150/month)
**Apply by:** 9 Sep '26
**Openings:** 6

### Day-to-day responsibilities
1. Contribute to the development of Reneo, a digital platform combining marketplace, social commerce, and live shopping, by building web and mobile interfaces using React, TypeScript, and React Native.
2. Develop and integrate backend services, databases, APIs, and Agora RTC-based livestreaming features, including livestream creation, broadcasting, audience participation, co-hosting, live chat, reactions, moderation, recording, and AWS S3 storage.
3. Develop marketplace and livestream replay features, participate in testing, debugging, performance optimization, and security improvements, and collaborate with the development team using Git/GitHub to deliver a fully functional Reneo MVP within an intensive one-month development sprint.

### Skills required
AngularJS, Bubble.io, CSS, HTML, JavaScript, Mailchimp Open Commerce, MongoDB, MySQL, Node.js, PHP, Python, React

### Who can apply
1. Available for the work-from-home internship
2. Can work 7:30 am – 4:30 pm IST (company local hours: 8:00 am – 5:00 pm Bangladesh Time)
3. Can start between 9th Aug '26 and 13th Sep '26
4. Available for full 3-month duration
5. Have relevant skills and interests
(Women wanting to start/restart their career can also apply.)

### Other requirements
1. Final-year students, recent graduates, or highly skilled candidates in CS/Software Engineering/Web-Mobile Development or related fields are preferred.
2. Strong practical knowledge of React, JavaScript/TypeScript, and Git required.
3. Experience with Supabase, PostgreSQL, React Native, WebRTC, Agora, AWS, or Vercel is a strong advantage.
4. Candidates should demonstrate technical ability via at least one functional project, GitHub repo, application, or portfolio.
5. Must be comfortable in a fast-paced environment, solving problems independently, and collaborating with a team.
6. Immediate full-time availability preferred.

### Perks
Certificate, Letter of recommendation

### About the company
Active in several industries through its subsidiaries (energy, artificial intelligence, travel, etc.), currently recruiting 30 interns in the field of Artificial Intelligence. The internship program lasts 6 months and covers various profiles. Based on performance, selected candidates may be offered a full-time position.

Hiring since August 2025 · 7 opportunities posted