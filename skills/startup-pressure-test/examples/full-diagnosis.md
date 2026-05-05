# Worked Example — `full` mode

Use this to calibrate severity, specificity, and tone. The output below is a realistic, end-to-end application of the `full` mode to a single idea. Match this resolution: every score tied to evidence, every flaw specific, every action concrete.

## Input

> Use the startup-pressure-test skill to do a full diagnosis on this idea: a desktop app that turns local screen recordings into short, captioned clips for indie hackers posting product demos on X and LinkedIn. Target customer is solo devs and small SaaS founders. Pricing: $19/month.

## Output

**Verdict**

Weak — pivot required.

The idea solves a real-but-mild pain that's already crowded by free tools (CapCut, Descript, ScreenStudio) and by built-in OS features. The wedge isn't tight enough to pry users off what they already use, and the buyer (cost-sensitive solo devs) is structurally hard to monetize at $19/month.

**Scorecard**
| Area | Score | Read |
|---|---:|---|
| Pain intensity | 2/5 | Posting demos is annoying, not painful — devs ship without them all the time. |
| Buyer clarity | 3/5 | "Solo devs/small SaaS founders posting on X" is concrete but covers many subsegments. |
| Urgency | 1/5 | No deadline or revenue trigger. People defer demo posting indefinitely. |
| Differentiation | 1/5 | Captions + clips is a feature already shipped by 4+ tools the target uses. |
| Speed to validate | 4/5 | Easy to test with a Loom + Submagic workflow before any code. |
| Founder advantage | ? | Unknown from idea alone — ask whether the founder ships products on X today. |

**Core Assumption**

Indie hackers will pay $19/month for "captioned demo clips" as a standalone tool, instead of rolling them into a free or generalist video editor they already use.

**Fatal Flaws**
| Risk | Severity | Why It Matters | Fast Test |
|---|---|---|---|
| Captioned clips is a feature, not a product | High | Descript and CapCut do this for free or freemium; standalone tool needs another reason to exist. | Manually post 10 demos using ScreenStudio + auto-captions. Measure time saved vs. proposed tool. |
| No urgency forces purchase | High | Devs delay posting demos for weeks/months — they will not pay monthly to do something they procrastinate on. | Find 5 indie hackers who posted demos this week. Ask what they used and why. |
| Buyer is also user but rarely the customer | Medium | Solo devs are notoriously cheap on tooling that is not core to building/shipping. | Pre-sell at $19/mo to 10 founders. Fewer than 2 yes = signal. |

**Problem Reality**
- Pain: friction posting demo videos — captions, framing, length, platform-specific aspect ratios.
- Early adopter: indie devs already posting weekly demos on X who currently combine ScreenStudio + Submagic and complain about the workflow.
- Vitamin or painkiller: vitamin. Demos help marketing; not posting one isn't fatal.

**Competition**
- Current behavior: ScreenStudio for recording, Submagic for captions, CapCut for trimming. Or: don't post demos at all.
- Real enemy: not posting (procrastination + "good enough is good enough").
- Differentiation needed: must collapse the workflow or hit a specific platform constraint (e.g. X aspect ratio + auto-clip on launch tweet). "Captioned clips" alone won't do it.

**First 10 Customers**
1. DM 30 indie hackers who posted product demos on X in the last 7 days. Ask what they used and what sucked. Don't pitch.
2. From the 30, find 5 who currently combine 2+ tools. Offer to do their next demo by hand for free in exchange for a 20-minute call.
3. Convert 3 of those 5 to paid using a Loom-based service workflow before any code is written.

**MVP**
- Build: a Loom-based service. The founder cuts, captions, and posts demos for paying customers manually for 2 weeks.
- Cut: the desktop app, the editor UI, payment flows. Use Stripe Payment Links.
- 2-week test: 3 paying customers at $19+/mo who renew once, OR a clear retention signal (using the service ≥ 2x/week per customer). Otherwise: pivot.

## What this example demonstrates

- **Verdict is direct** ("Weak — pivot required") with 2-3 sentences of justification, not hedged.
- **Scores tie to evidence**, not vibes — specific tools and behaviors named ("CapCut, Descript, ScreenStudio", "posted demos this week").
- **`?` is allowed for unverifiable rows** rather than inventing a score. The skill's own rule is that scores must be tied to evidence; explicit unknown beats fabricated certainty.
- **Fatal flaws are specific to this idea**, not generic startup advice. Each has a fast test attached.
- **First 10 customers is manual and founder-led** — no ads, no automation, no growth hacks.
- **MVP cuts to the riskiest assumption** (will anyone pay) and tests it without writing code.
- **Pivot signal is built into the MVP** — the 2-week test has an explicit decision rule.
