### 90‑Day Bug Bounty Roadmap (for a Python‑literate Web Dev, Beginner in Security)

- Time: 10–15 hours/week, 70% practice, 30% study
- Focus: Auth/Access control (IDOR), XSS (incl. DOM), SSRF, API issues, misconfigurations
- Rule: Only test assets where you have explicit permission (platform scope or VDP)

## One‑time prep (Day 0)
- Accounts: HackerOne, Bugcrowd, Intigriti, YesWeHack (enable 2FA)
- Core tools: Burp Suite Community, Postman, a Chromium browser, a notes app (Notion/Obsidian)
- Browser add‑ons: Wappalyzer, Cookie‑Editor, ModHeader, JSONVue
- Wordlists: SecLists
- Optional VM: UTM + Kali if you want Linux‑only tools later
- References: OWASP Top 10, PortSwigger Web Security Academy, NahamSec’s “No BS Roadmap”

## Weekly cadence (each week)
- Daily (45–90 min): quick recon or endpoint review, 1–2 Burp‑driven tests, log findings
- Weekly: 3–5 PortSwigger labs or 2 writeups replicated, 1–2 mock or real reports
- Deliverables: tangible artifacts (notes, screenshots, report drafts)

---

## Month 1 — Foundations, Recon, and Access Control

### Week 1 — Web security orientation + lab setup
- Goal: Understand HTTP/headers/cookies, set up tooling, practice interception
- Learn:
  - HTTP requests/responses, status codes, caching, auth headers
  - Cookies, sessions, JWT basics, CORS
  - Read: OWASP Top 10 overview; skim “Web Hacking 101”
  - Resources: [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP), [OWASP Top 10](https://owasp.org/www-project-top-ten/), [PortSwigger Academy](https://portswigger.net/web-security)
- Practice:
  - Configure Burp (CA cert), intercept/modify traffic, replay in Repeater
  - Do PortSwigger “Academy Starter” + “Authentication: Basics”
- Deliverables:
  - Notes with 10+ annotated request/response examples
  - A personal testing checklist: login, registration, reset, logout, session handling
- Python angle:
  - Write down how you’d reproduce one Burp request in Python (no code yet—just steps)

### Week 2 — Recon basics that feed manual testing
- Goal: Build a repeatable recon workflow to find viable web targets and endpoints
- Learn:
  - Subdomain discovery concepts, liveness checks, JS file discovery, URL sources (Wayback/OTX/CommonCrawl)
  - Reading robots.txt, sitemap.xml; tech fingerprinting
- Practice:
  - Pick one VDP program; enumerate subdomains (conceptually) and filter to live HTTPS
  - Collect JS files, extract endpoints, list login/admin panels
- Deliverables:
  - A “Recon v0” workflow diagram and a shortlist of 10–30 alive hosts (with titles/tech)
  - A notes page of interesting URLs and features per target

### Week 3 — Broken Access Control/IDOR + Injection basics
- Goal: Master what pays most: access control flaws
- Learn:
  - IDOR patterns, object key guessing, predictable IDs, path vs query param access, mass assignment
  - Injection overview (SQLi basics), parameter tampering strategy
- Practice:
  - PortSwigger tracks: Access Control (do all “Basic/Practitioner”), Authentication modules (role changes), 2–3 SQLi basic labs
  - In Burp Repeater: swap user IDs, remove/alter authorization headers, test vertical/horizontal access
- Deliverables:
  - 3 mock reports for IDOR‑type lab findings (with clear impact and steps)
  - A ready “Access Control” test checklist (IDs, UUIDs, filtering, ownership checks)
- Python angle:
  - Draft a plan to iterate through IDs/endpoints systematically (again, just the plan)

### Week 4 — API thinking + workflow integration
- Goal: Treat the app as an API: endpoints, verbs, auth, error patterns
- Learn:
  - REST conventions, JSON handling errors, JWT verification pitfalls, cookie vs token auth, rate‑limit basics
  - Common API misconfigs (CORS, verbose errors, missing auth on admin endpoints)
- Practice:
  - Use Postman on a VDP asset: map endpoints, collect example requests, negative testing
  - PortSwigger: Access Control advanced; API labs (if available)
- Deliverables:
  - One complete “Target Card” with: endpoints list, auth model, roles, sensitive actions
  - 1–2 mock reports on API auth/IDOR issues from labs

---

## Month 2 — Exploitation depth: XSS, SSRF, Auth flows

### Week 5 — SSRF + server‑side gotchas (high impact)
- Goal: Understand SSRF variants and validation bypasses
- Learn:
  - SSRF via URL parameters, redirect chains, DNS rebinding basics, internal metadata endpoints
  - File fetching/upload features as SSRF primitives
- Practice:
  - PortSwigger SSRF labs: classic + blind patterns
  - Identify potential SSRF features in scopes (URL fetchers, image processors, webhook testers)
- Deliverables:
  - A SSRF decision tree: where to look, how to test, what to try next
  - 2–3 lab‑based SSRF PoCs documented with steps and expected responses

### Week 6 — XSS mastery: Reflected, Stored, DOM
- Goal: Develop a consistent XSS discovery/validation flow
- Learn:
  - Sinks and sources, context‑based payload crafting, CSP bypass themes, DOM‑based routing pitfalls
  - Sanitization failures in templating/front‑end frameworks
- Practice:
  - PortSwigger XSS track: cover all practitioner‑level labs
  - Manually identify input reflection points; examine JS to find DOM sinks
- Deliverables:
  - An XSS payload notebook organized by context (HTML, attribute, JS, URL, SVG)
  - 3 lab PoCs with clear reproduction steps and screenshots

### Week 7 — Authentication workflows, password resets, sessions
- Goal: Break auth edge cases safely
- Learn:
  - Reset tokens, link reuse, token leakage, weak token entropy, email enumeration
  - Session fixation/rotation, insecure remember‑me, cookie flags (Secure/HttpOnly/SameSite)
- Practice:
  - PortSwigger Authentication/Session labs (focus: reset flow, MFA bypass patterns, JWT alg/confusion basics)
  - On a VDP target: map the entire auth lifecycle (register→verify→login→reset→logout)
- Deliverables:
  - Auth test checklist covering: registration, verification, reset, MFA, device trust, session renewal
  - 2 polished mock reports (one reset flaw, one session/cookie issue)

### Week 8 — Chaining for impact + report quality
- Goal: Turn low‑sev into high‑sev via chains; write excellent reports
- Learn:
  - Chains: Open Redirect → SSRF, JS leak → IDOR, weak CORS → token theft → account takeover
  - Report anatomy: title clarity, steps, impact quantification, CWE/CVSS
- Practice:
  - Revisit your VDP shortlist: attempt 1–2 chains end‑to‑end
  - Read and replicate 3 public writeups with chains (summarize the key pivot)
- Deliverables:
  - One chain reproduced in a lab; one chain attempt documented on a live scope (even if inconclusive)
  - A reusable report outline tailored to your style (title, scope, steps, PoC, impact, remediation)

---

## Month 3 — Live hunting, consistency, and scaling

### Week 9 — First live submissions (VDPs welcome)
- Goal: Submit clean, reproducible reports on low‑competition programs
- Learn:
  - Scoping discipline, rules of engagement, what is in/out
  - Program selection heuristics: tech you know, clear scope, quieter programs
- Practice:
  - Choose 2 beginner‑friendly programs; run your full workflow (recon → shortlist → test → report)
- Deliverables:
  - 1–2 live submissions with strong evidence (screenshots, exact requests/responses)
  - A triage feedback log (duplicates/NA reasons and your takeaways)

### Week 10 — Easy wins + JS mining
- Goal: Systematically harvest common mistakes quickly
- Learn:
  - Open Redirect patterns, CORS misconfig recognition, exposed JS secrets/endpoints, forgotten subdomains
- Practice:
  - Extract, read, and annotate JS files; search for API keys, hidden endpoints, feature flags
  - Validate nuclei‑like hits manually; never submit scanner output without proof
- Deliverables:
  - 2 more submissions (e.g., misconfig + JS exposure/endpoint abuse)
  - A JS review checklist (signatures to scan, patterns that indicate risk)

### Week 11 — Reporting excellence and speed
- Goal: Reduce report friction; improve acceptance odds
- Learn:
  - CWE mapping, CVSS estimation, remediation phrasing that helps engineers
- Practice:
  - Convert 3 lab findings into publication‑ready reports
  - Rewrite one of your live submissions for clarity and impact
- Deliverables:
  - A personal report template with placeholders (scope link, roles affected, PoC artifacts list)
  - A short “evidence pack” checklist (what to capture every time)

### Week 12 — Scale responsibly
- Goal: Build a sustainable pipeline you can run weekly
- Learn:
  - Prioritization: which assets and features pay off for you
  - Scheduling: batching recon, rotating programs, reviewing duplicates
- Practice:
  - Maintain 4–6 active programs; rotate one new program per week
  - Allocate time: 30% recon, 60% manual testing, 10% reporting polish
- Deliverables:
  - Consistent weekly routine yielding 1–2 submissions
  - A “what worked/what didn’t” retrospective and plan for next quarter

---

## Daily micro‑routine (45–90 minutes)
- Recon/status check on 1 target: new subdomains/pages/endpoints/features
- Deep‑dive 1 feature flow in Burp/Postman (auth, access control, file upload, URL fetchers)
- Log findings, payloads, bypass attempts, and any odd errors or headers

## Weekly checklist (high signal)
- Add 1–2 programs that match your tech strengths; drop noisy ones
- Complete 3 PortSwigger labs in your current focus area
- Produce 1–2 reports (VDPs count)
- Review 3 duplicates from others; note how to avoid landing on them

## Program selection heuristics
- Prefer: well‑scoped web/API, tech you know, fresh/quiet programs, detailed rules
- Avoid (for now): “all internet‑facing assets,” heavy crowds unless you have a niche angle

## Evidence and report quality (what to include)
- Title with impact and asset; exact scope link
- Clear, numbered Steps to Reproduce
- Exact requests/responses (redact secrets); screenshots or short captures
- Impact explained in business terms; affected roles/tenant scope
- CWE and estimated CVSS; practical remediation
- Reproducibility statement (Always/Sometimes/Hard)

## Milestones
- Day 7: Tooling ready, 1–2 PortSwigger intro labs documented
- Day 21: Recon workflow v0, 5+ access control labs, 3 mock reports
- Day 45: 1–2 VDP submissions, at least one SSRF or XSS PoC in labs
- Day 75: 4+ total submissions, one chain attempt
- Day 90: 6–8 total submissions, at least 1 valid triaged

## Common pitfalls to avoid
- Submitting scanner output without manual proof
- Ignoring scope or rate limits
- Overlooking access control on “boring” endpoints (update/delete/export)
- Neglecting logout/session rotation and password reset edge cases
- Burnout: keep sessions short and focused; take breaks

## Tailoring for you (Python‑savvy web dev)
- Lean into access control and API testing early; your web intuition helps
- Treat “build features → break features” as your mental model: enumerate flows as if you were the developer
- When ready, automate small, safe steps (URL collection, change monitoring) but keep exploitation manual

If you want, share 2–3 stacks you know best (e.g., React/Next, Django/Flask, Node/Express) and I’ll suggest matching program types and a short, stack‑specific testing checklist for Week 9 onward.

- Refined a 12‑week plan for a Python‑literate web dev new to security: weekly goals, what to learn, labs to do, practice tasks, deliverables, daily/weekly routines, milestones, and report quality criteria—no scripts included.
