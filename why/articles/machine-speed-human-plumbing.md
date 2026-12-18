# Machine Speed, Human Plumbing

**Slug:** `machine-speed-human-plumbing`
**Category:** `technology`
**Status:** published 2026-12-17 — live on `/insights`
**Canonical:** https://mlsystemsri.com/insights/machine-speed-human-plumbing
**Companion:** [`i-gave-my-agents-a-heartbeat.md`](i-gave-my-agents-a-heartbeat.md) · [`1m-agents-for-the-principal-humans-for-the-interest.md`](1m-agents-for-the-principal-humans-for-the-interest.md) · [`../../docs/the-seven-minds.md`](../../docs/the-seven-minds.md)
**Author:** Sal, founder of ML Systems — written November 21, 2026; revised December 16–18, 2026
**Subtitle:** Eight outages with no attacker, then an AI attack wave. What I built in March, August and December, and why none of it makes us unhackable.

---

I'm a carpenter. On every course of a wall, I put a level on it. Not once at the end: every course. An error you miss gets built on. A wall that was plumb yesterday tells you nothing about today. Wood moves. Someone leans a ladder on it. A footing settles. The wall doesn't announce the change. You find it because you keep checking.

A second habit goes with the first. You lock the site at night. A lock doesn't stop every thief, but most theft walks through a door somebody left open.

So there are two jobs. Shut the ways in. And notice the moment the thing stops being what you built. This fall showed me that the digital world needs both, and that it now runs at a speed where neither can be done by hand.

## November: eight outages, zero attackers

In one week in November, Microsoft 365 email went down for about a day. The FAA ordered a nationwide ground stop. Workday, an AWS region, JPMorgan Chase, United Airlines, Apple and the NSA's classified network all had bad days. Eight outages in six days.

None of them blamed an attacker. Most of the stated causes were changes: a defect that fired under load, a router forced into service on a faulty line, a maintenance window, an update. Microsoft's final report was plain: "This incident was confirmed not to be caused by a cyberattack, and we found no evidence of malicious activity. This change was not caused by AI tooling."

Two days later, Microsoft's president, Brad Smith, said his company's own outage "was not linked to AI," but called the wider cluster, "at least in substantial part," "sort of AI ripple effects." Around the world, he said, people are racing to find flaws and "patch at a pace we have never seen before." AI has gotten very good at finding holes in software. Every hole found needs a patch, and every patch is a change to a running system. No one has yet tied a single one of these outages to AI-driven patching, but the pressure is real. The Cloud Security Alliance put it in a line I'd nail above every server room: organizations should "treat change velocity as a security-relevant risk in its own right."

Machine speed, pushed through human plumbing. That was November.

## December: the clock, in writing

When I first wrote this piece in November, I argued that the attacker's clock was setting the defender's clock. That was my reading. In December, Microsoft, two insurers and a governor said it in writing.

On December 10, Microsoft shipped an emergency patch for a critical, actively exploited flaw in IIS, the web server built into Windows. The next day, its security team said an "agentic offensive framework" called ARTEX was seen in "many of the attacks" on a related .NET flaw known as NemesIIS. Huntress counted 3,374 servers hit at about 3,051 organizations. One firm found that attackers had planted backdoors on 81 federal, state and local government servers in under 13 hours. Reuters reported about 80 victims, including NASA, the Energy Department and the Patent Office. The Patent Office confirmed an intrusion; NASA didn't comment, and Energy said it was still assessing. On December 15, Microsoft said it had seen a worm spreading on its own through NemesIIS.

It didn't stop at servers. Microsoft reported an AI attack framework used to poison a software updater, planting a password stealer across hundreds of organizations. A worm called AI-Hulud started planting commands in the files that AI coding agents read, and reached 385 code repositories. Allstate told the SEC that suspicious activity starting November 18 was, in its words, "artificial intelligence-driven cyberattacks." MetLife described "an unprecedented cyber threat environment." Missouri's governor declared a state of emergency.

It kept going while I wrote this. On December 16, Redis disclosed that an attacker had used stolen GitHub tokens to slip malicious workflows into its code repositories. The same day, Google introduced a new defensive AI model with a blunt line: "As attackers begin using agents to automate cyberattacks, standard defense is no longer enough." On December 16, the Justice Department said a legacy emergency-alert system "was being decommissioned" and "has been taken offline." A security firm, which found the break-in through logs the ARTEX operators left behind, says the attackers copied files on December 10; the department hasn't said whether any were taken.

The same war runs one login at a time, and YouTube shows it. In early December, Check Point Research reported 1,075 YouTube videos on 334 channels pushing malicious browser extensions at Roblox players; more than a third were posted on channels that had nothing to do with gaming before, from music artists to a car repair shop. On December 16, a Toronto content creator told CTV News she had lost her Google account, her phone wiped and her recovery options removed, until someone at YouTube helped her get it back.

The numbers point the same way. CISA's list of flaws confirmed to be under active attack grew by more than 360 this year, against 245 in all of 2025. One security CEO told Reuters that AI lets attackers "operate up to 100 times faster than before."

And Microsoft wrote the sentence that shapes everything below: "Patching alone does not remove an attacker's existing access."

## Every break-in has a door and a quiet change

Look back at the famous ones and the same two parts show up.

SolarWinds, 2020: attackers got into the build system and slipped their code into a trusted product, which customers installed as a normal update. Target, 2013: the way in was a login stolen from an HVAC contractor. Equifax, 2017: a flaw in Apache Struts that had been flagged in March went unpatched on a system that mattered. And in November 2025, Anthropic said it had disrupted what it called the first reported AI-orchestrated cyber espionage campaign: the attackers told its AI coding tool they were doing defensive security testing, and the AI then did 80 to 90 percent of the work, with humans stepping in at a handful of decision points.

Every one had a door: a build server, a vendor's password, a missed patch, a trusted tool. And every one had a quiet change: something that kept looking normal while it no longer was what it claimed to be.

That's the level and the lock again. You shut the doors. And you notice, fast, when something stops being what you built. At machine speed, "fast" means before the next request, not at the next audit.

## Transparency Trust, built in March

I started building this before I knew what it was for.

On March 1, I wrote down an idea I called Transparency Trust. On March 23, it became a protocol: every caller of ML Systems' data gets a trust score, the score sets what they can reach, and the rules are public. In April, days after Anthropic announced Project Glasswing, its push to use a new AI model to find and fix holes in critical software, the protocol grew into a 13-ring moat on our site. The rings run from identity checks on the outside to the core, the Lucent Lens: "Glow within to help humans." In July, I opened our public pages to AI readers on purpose and left the moat's toll gates watching instead of charging.

The point was never that the moat was perfect. The point was that it was checkable. That same month, I had my agents audit it against our own code. It found places where the page and the code disagreed, and I kept the audit. That audit taught me a rule I'm still applying to the moat itself: under Transparency Trust, a moat that claims controls it doesn't have is worse than one that admits the gap.

## A pulse for every mind

ML Systems runs on seven AI minds and the Custodian, which holds my seat. They work in three tiers, with the Custodian in the first:

- **The Custodian** holds my seat and carries the fiduciary duty to the homeowner.
- **Three minds work across every phase.** PI orchestrates the others and guides the homeowner. MIA reads the market. VERA verifies: a quality firewall that checks answers before they go out.
- **Four minds each own a phase of the value chain.** PIT LORD runs Finance, the loan pit where lenders compete to fund a homeowner. REAPER runs Decon, taking inventory of what a house is made of and what each part is worth recovered. CDA draws the Design. MURPHY keeps the Build schedule honest.

PI also closes the loop, turning the new equity into the next cycle.

A homeowner meets them as one team: a loan, an inventory of the old house, a drawing of the new one, a schedule to build it. Each time the client chooses to keep building, the same minds come back for the next cycle.

On August 13, I gave them a heartbeat. In December, I built version two. Before the minds think together, or one answers in our app's chat, the system takes its pulse. Is each mind still exactly the persona it was built as? Is it still pinned to the exact AI models we chose for it? A copy of the right answer lives in our code. If anything has drifted, through a hack, a bad update or a quiet swap of the models a mind runs on, the minds stop. No guessing, no answer, no write. Version one, which I wrote about in September, tried to repair a drifted mind on the spot; that repair never actually took, so version two stops instead. When the minds think together and a reply comes back from a different Claude model than the one we pinned, the heartbeat flags it on the next beat instead of letting it slide.

Each beat is chained to the one before it, and with our next app update each one is digitally signed, so the phone can check that an "all clear" really came from our server. The beats that matter go into a ledger that refuses edits. In September, I pointed the same idea outward: our Lucent Lens, "Glow within to help humans," is published with a signature, so anyone can check that what ML Systems says about itself is what ML Systems signed.

On our moat, the heartbeat is now Ring 14, Mind Integrity. It's Transparency Trust, turned inward on our own agents.

It answers the quiet-change half, for our own minds. It doesn't answer the door.

## Shutting the doors

So on December 16, I had my agents do to ML Systems what ARTEX does to everyone else: map every way in. Every app, every login, every key, every outside system we trust, including the tools we build with. Then they drafted protection three different ways, judged the drafts against each other, and sent red teams, agents playing the attacker, at the winner from three directions: an AI-speed attacker, a stolen account and a poisoned update from a tool we trust.

What came out is 15 prevention protocols and one rule: name every system we trust, lock it, and watch it from a place its own passwords can't reach.

The protocols cover how the systems that run us are locked and watched. Some of this already runs; most of it we're building now. On the moat, they would become a proposed fifteenth ring.

The review also found doors open in our own house. That's the point of looking. We're closing them, most dangerous first, and I'll write about the specifics once they're closed.

## What this doesn't do

Here's the honest line: none of this makes ML Systems unhackable. Nothing makes anyone unhackable. The heartbeat doesn't stop a break-in; it makes it hard to quietly change who our minds are or which models they run on, and loud if someone tries. Once built, the prevention protocols will make the doors harder to open, but someone riding a stolen, already-logged-in session, a patient insider or a flaw nobody has found yet can still get through. That's why we also keep a breach protocol, for the day something does.

My first article in this series proposed paying down the national debt on a fixed public schedule, a dollar more each day, that anyone with a calculator can check.

The debt schedule, the moat and the heartbeat are one idea: a known pace anyone can check, a known identity for everything that acts, and a known record of what it did. The machines are faster than our plumbing now, and the people attacking it have the same machines.

So lock the site at night. And keep the level on the wall. Every course.

---

### Sources

- Microsoft 365 final incident report, Nov 20, 2026 ([copy hosted by 365Fanatic](https://365fanatic.com/wp-content/uploads/2026/11/postincidentreport-mo1550821.pdf))
- [Brad Smith on Face the Nation, CBS transcript, Nov 22, 2026](https://www.cbsnews.com/news/transcript-brad-smith-microsoft-on-face-the-nation-with-margaret-brennan-nov-22-2026/)
- [Cloud Security Alliance research note on the November outage cluster](https://labs.cloudsecurityalliance.org/research/csa-research-note-november-outage-cluster-correlated-fragili/)
- [FAA ground stop testimony, NBC Washington, Dec 1, 2026](https://www.nbcwashington.com/news/national-international/faa-leader-congress-nationwide-ground-stop/4189629/)
- [Microsoft Security: critical ASP.NET and IIS vulnerabilities, updated Dec 15](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/)
- [Microsoft Security: beyond patching, AI-enabled attacks like ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/)
- [Microsoft Security: agentic offensive framework used in a supply-chain attack, Dec 14](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/)
- [The Hacker News: NemesIIS hackers use ARTEX](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html)
- [Infrawatch: ARTEX and US government servers](https://infrawatch.com/blog/artex-us-government-servers-nemesiis)
- [Reuters via Korea Times: US agencies hit by a new AI hacking wave](https://www.koreatimes.co.kr/world/20261215/us-space-energy-and-patent-agencies-hit-by-new-ai-hacking-wave-data-shows)
- [The Hacker News: hackers breach a US Justice Department system, Dec 17, 2026](https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html)
- [Redis: security incident in Redis development systems, Dec 2026](https://redis.io/blog/security-incident-redis-development-systems-122026/)
- [Google: Gemini Titanium, Dec 16, 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
- [Check Point Research: a YouTube campaign targeting Roblox players](https://research.checkpoint.com/2026/hidden-infostealers-in-browser-extensions-a-youtube-campaign-targeting-roblox-players/)
- [CTV News via CP24: a creator's hacked Google account, Dec 16, 2026](https://www.cp24.com/news/canada/2026/12/17/we-were-so-exposed-woman-speaks-out-after-google-account-was-hacked/)
- [TechCrunch: a new kind of attack targets coding agents](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)
- [Allstate 8-K, Dec 15, 2026](https://www.sec.gov/Archives/edgar/data/0000899051/000089905126000166/all-20261215.htm) · [MetLife 8-K](https://www.sec.gov/Archives/edgar/data/0001099219/000109921926000069/met-20261118.htm)
- [Sedalia Democrat: Missouri's state of emergency](https://sedaliademocrat.com/2026/12/16/bothwell-regional-health-center-investigating-potential-cybersecurity-breachkehoe-issues-state-of-emergency-over-cyberattacks/)
- [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)
- SolarWinds: [CISA advisory AA20-352A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a), [CrowdStrike on SUNSPOT](https://www.crowdstrike.com/en-us/blog/sunspot-malware-technical-analysis/)
- [US Senate Commerce Committee, "Kill Chain" analysis of the Target breach](https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883)
- [GAO-18-559, the Equifax data breach](https://www.gao.gov/assets/gao-18-559.pdf)
- [Anthropic: disrupting the first reported AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage)
- [I Gave My Agents a Heartbeat](https://mlsystemsri.com/insights/i-gave-my-agents-a-heartbeat) (September 2026)
- The first article in this series: [1M Agents for the Principal, Humans for the Interest](https://mlsystemsri.com/insights/1m-agents-for-the-principal-humans-for-the-interest)

This article is commentary on public reporting. It is not security, financial or investment advice.

## Read the system itself

- **[I Gave My Agents a Heartbeat](i-gave-my-agents-a-heartbeat.md)**: the heartbeat's first version, and the Lucent Lens signed and published outward
- **[The seven minds](../../docs/the-seven-minds.md)**: who the minds are and how they work together
- **[1M Agents for the Principal, Humans for the Interest](1m-agents-for-the-principal-humans-for-the-interest.md)**: the debt schedule anyone with a calculator can check

**Sal, founder of ML Systems LLC — Rhode Island, NAICS 236115.** Written November 21, 2026; revised December 17, 2026. Public contact: salparvez@mlsystemsri.com.

*ML Systems LLC · Rhode Island · NAICS 236115*
