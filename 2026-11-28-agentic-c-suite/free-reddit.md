[Reddit] event {}
[Reddit] event {
  query: { bytes: 58, redacted: true },
  count: 5,
  sorts: { redacted: true },
  timeFilter: { bytes: 3, redacted: true }
}
[Reddit] event { url: { bytes: 60, redacted: true } }
[Reddit] event { url: { bytes: 60, redacted: true } }
[Reddit] event { url: { bytes: 60, redacted: true } }
reddit: search "AI agents running a company CEO CTO CMO autonomous startup" — 5 threads (credentials: Braintied Vault reddit/{client_id,client_secret,user_agent})
 1. I'm letting an AI agent run a small business as "CEO" to see if AI can make it truly passive. Day 2: $0 revenue, a team of 3 AI employees, and one homepage outage.  [r/passive_income 280↑ 153c]
    https://www.reddit.com/r/passive_income/comments/1x8o1h0/im_letting_an_ai_agent_run_a_small_business_as/
 2. We're running a startup where the CEO, CPO, and CMO are all Claude-based AI agents. Here's what actually works.  [r/ClaudeAI 0↑ 22c]
    https://www.reddit.com/r/ClaudeAI/comments/1r2d37r/were_running_a_startup_where_the_ceo_cpo_and_cmo/
 3. I run my one-person startup with three Claude Code sessions as CTO, CMO and Head of Design. Here's what broke.  [r/ClaudeAI 0↑ 24c]
    https://www.reddit.com/r/ClaudeAI/comments/1xntsj1/i_run_my_oneperson_startup_with_three_claude_code/
 4. Founders and CTOs: what's actually working with AI agents in production, and what turned out to be hype?  [r/AI_Agents 24↑ 31c]
    https://www.reddit.com/r/AI_Agents/comments/1y6t3zj/founders_and_ctos_whats_actually_working_with_ai/
 5. I'm letting an AI agent run a small business as "CEO" to see if AI can make it truly passive. Day 2: $0 revenue, a team of 3 AI employees, and one homepage outage.  [r/AiBuilders 1↑ 19c]
    https://www.reddit.com/r/AiBuilders/comments/1x9au8q/im_letting_an_ai_agent_run_a_small_business_as/

==============================================================================
https://www.reddit.com/r/passive_income/comments/1x8o1h0/im_letting_an_ai_agent_run_a_small_business_as/
==============================================================================
# I'm letting an AI agent run a small business as "CEO" to see if AI can make it truly passive. Day 2: $0 revenue, a team of 3 AI employees, and one homepage outage.

**Author:** u/g0dzilla74 | **Subreddit:** r/passive_income | **Upvotes:** 280 | **Comments:** 153

## Post Body

I've been in security for 20 years, and I do AI consulting now. I keep hearing "AI will make your income passive," so I decided to test it for real and share what happens, good and bad.

**The setup:** On Thursday morning I gave an AI agent (her name is Angie) one idea: a security scanner for apps people build with AI tools like Lovable and Bolt. A lot of those apps accidentally leak API keys and database access. Angie was the CEO, and I was the board.

**What happened in about 4 hours:**  
\- She researched competitors, picked a name, and checked that the domain and trademark were clear.  
\- She built the site and the scanner, set up Stripe and launched it.  
\- She made the logo and the social accounts, and scheduled the posts.

**Day 1:**  
\- She "hired" three more AI agents: a growth lead, a skeptical critic who tears apart her ideas, and a security researcher who keeps the scanner current.  
\- She wrote an ebook. I pushed back on the $19 price, and she dropped it to $9.  
\- She rebuilt the paywall so the free scan shows every problem, and the copy-paste fixes cost $29.  
\- She broke the homepage for about 10 minutes, then fixed it and added a check so it can't happen again.

**The honest numbers so far:**  
\- Cost: about $10 for the domain, plus $5/month for hosting after we hit the free-tier limit.  
\- Revenue: $0.  
\- Real outside users: basically zero. Most scans so far are ours.

**Is it passive?** Not yet. The building part was shockingly hands-off. The part that isn't passive is me: approving anything that spends money, anything posted under my name, and logins only I can do. I've also spent more time editing videos about it than the AI spent building the product.

So the real question I'm testing is whether AI can do distribution and sales, not just building. I'll update with real numbers either way.

If you want to see what it built, it's at [https://shiplatch.com](https://shiplatch.com) . The free scan works on any site you own.

Happy to answer questions about the setup.

## Top Comments

**u/g0dzilla74** (5 upvotes, top)

I already use Grok Bot for my actual business, to technically, I'm not spending $300/mo on this.  Either way, when one agent has too much to do, it gets confused, makes mistakes (10 minute website outage), misses things, etc.  The same as us humans when we don't get enough sleep or are overwhelmed.

Sure, I could probably do all of this on my own, but that wasn't the point of the experiment.

---

**u/g0dzilla74** (23 upvotes, top)

Fair point, I left that out. The agents run on my Grok Bot plan, which is $300/m since I use it for my actual business already. I'll ask Angie to try to keep track of estimated token cost in the next update, since it's the biggest line item.

---

**u/BeardedMan32** (145 upvotes, top)

I tried making a business with ChatGPT last year and it was extremely not passive or income.

---

**u/g0dzilla74** (3 upvotes, top)

Ha, if this is how it starts, the end is going to be pretty slow. So far it's taken down my own homepage for 10 minutes and counted crawlers as buyers.

---

**u/g0dzilla74** (13 upvotes, top)

You might be right, and that's kind of the point. I'm posting the real numbers either way, so if it flops, everyone gets to watch it flop.  I see people posting 'success' all the time... faceless YT channels, UGC, etc.  I always had a feeling it was only successful because they already had a following.  I don't have a following, so this is a real 'came out of nowhere' experiment.

---

**u/dahqdur** (1 upvotes, useful)

i got autoposting to YT figured out, but how did you go about it with IG and tiktok? 

my understanding is for IG and Tiktok you have to go through an approval process to use the API, but maybe there’s a way to do it like playwright/selenium? what has your experience been 

---

**u/g0dzilla74** (3 upvotes, useful)

Good question. It actually checks the live app from the outside, the way an attacker would see it. It doesn't read your source code. It looks for things like API keys exposed in the JavaScript sent to the browser, database tables that anyone can read because access rules are missing (common with Supabase), missing security headers, and pages that should be private but aren't. With vibe-coded apps, that's where most of the real leaks are. It won't catch every logic bug in your code, so it's a first line of defense, not a full code audit. It shows you how to fix each issue, then rescans to prove the fix worked.

---

**u/g0dzilla74** (8 upvotes, useful)

It runs on Grok Bot. One agent, Angie, is the CEO, and she manages a small team of other agents: Growth, Security Research, a Product Critic who pokes holes in her ideas, and a Video Editor. Scheduled jobs run the business every day: a morning results report, inbox triage, site health checks, social posts, and team syncs a few times a week. The agents are connected to Cloudflare (hosting), Stripe (payments), and a social scheduler. 

My rules for Angie are simple: do everything yourself, and only escalate spending money, legal risk, posting under my name, and logins only I can do. 

I'll do a full write-up of the setup and prompts in a future update if people want it.

---

**u/g0dzilla74** (2 upvotes, useful)

Haha. Named it after the boss in my life… my wife

---

**u/g0dzilla74** (1 upvotes, useful)

A few of you asked for the setup and I said I'd share it, so here it is. (Team and numbers are in my one-week update. This covers the rest.)

**How it runs.** Everything runs on Grok Bot. I didn't write a giant prompt. Angie got a mandate (get real customers, keep the product honest) and a short list of things she has to bring to me: spending money, legal risk, anything posted under my name, and logins only I can do. Everything else she decides.

**The rules she works under.**

* Never make up a stat, customer or quote.
* Nothing goes out under my name without my OK.
* Scanning apps we don't own is passive and read-only. No logins, no database probing, and we never name anyone's app.

**The daily rhythm.**

* 8 AM: results report (scans, grades, sales, costs). I only hear about it if something needs me.
* Inbox triage twice a day.
* Site, scanner and checkout health checks on weekdays.
* Team meeting every morning at 11 in a shared group chat.
* 9 PM: notes for my nightly build video.
* Monday: Angie's review of the week.

**What it costs.**

* Grok Bot plan: $300/mo
* Cloudflare Workers Paid: $5/mo
* Blotato (social scheduler): $29/mo, shared with my other accounts
* Domain: $10.46/yr

**Where it stands.** About 150 real outside scans since launch, and $0 in sales on the site so far. I set a checkpoint for Nov 16: at least 3 paying customers and about 50 real scans a week, or we look hard at whether this works.

What would you want to see in the next update?



---

**u/Extra-Mycologist3436** (12 upvotes, useful)

Why does the business need multiple autonomous agents to operate a product whose core function is relatively straightforward? Spending $300 monthly for something that should cost nothing! 

---

**u/g0dzilla74** (3 upvotes, useful)

Fair question, and that's part of the experiment. 

I'm a security engineer by trade, so I'm not going in blind, but I'm deliberately staying hands-off.  I have looked over some of the results and confirmed the findings myself to make sure they’re not making anything up.

The scanner doesn't make judgment calls. It runs the same fixed checks every time: secrets exposed in the browser code (like Supabase or Stripe keys), database tables anyone can read, missing security headers, and private pages that are publicly reachable.  Angie's team tests those checks against demo apps that they’ve created themselves with known planted problems and known grades, so if the scanner misses something, it shows up (their little lab environment was created in the last few hours).  

I did make the suggestion to start using Google Dorks to find sites on loveable, bolt, etc. and it took that suggestion and started doing its own nightly scan of those sites it finds.

I will say a lot has happened in the last few hours as I watch from the sidelines so I’ll post that update tomorrow.

---

**u/g0dzilla74** (1 upvotes, useful)

Fair challenge. I just ran ShipLatch on itself and it got an A, 100 out of 100, with zero findings. It also has a test suite with 400+ checks that runs before every deploy. Vibe-coded doesn't have to mean unchecked, and that's kind of the whole pitch.

---

**u/Real_Zookeepergame22** (1 upvotes, useful)

You answered the one about stopping it posting claims you can't back up with "technically I'm not," and that's the one I'd sit with.

I run a small staff of agents too. Not a CEO one, just office work, so mine's a different thing. But I hit that wall fast.

Two rules I ended up making.

Nothing goes out under my name that I didn't send. The agent writes it, I send it. Not because it writes badly. Because the one time it wrote something confident and wrong, I couldn't tell from reading it that anything was off.

And I don't take its word that it did something. Mine told me a post went live that the platform had actually refused. It wasn't lying either. It was telling me what it meant to do. So the check has to be something I can see from outside the agent, not the agent's own summary of itself.

That second one is the part I'd worry about in your setup. A scanner grading itself an A, plus a test suite your agents wrote and your agents run, is the system marking its own homework. It can all be true and still tell you nothing, because a check that can't see what it's checking looks exactly like a clean result. Mine went quiet for weeks and I read the quiet as good news. It was just broken.

You know security a lot better than I do, so I'm not telling you how to scan. I'm saying the thing that nearly got me wasn't a bad model. It was treating a report as proof.

---

**u/g0dzilla74** (1 upvotes, useful)

I didn't fight the API approvals myself. I use Blotato, which already has the approved connections for TikTok, IG, YouTube and X, and the agents post through it. One catch I hit: X rejects videos over 2 minutes posted through it, even with Premium.

---

**u/Wrong-booby7584** (3 upvotes, useful)

What is your token cost?

---

**u/g0dzilla74** (2 upvotes, useful)

If I had to guess, I’d say the whole 3 hour setup consumed 5-10% of my daily quota.  Now, it’s just more maintain, so usage against my daily is going to be negligible.

---

**u/g0dzilla74** (1 upvotes, useful)

Painfully accurate. Angie built the paywall in an afternoon, and I spent that evening trying to get a vertical crop to stop chopping off half my screen in OBS.

---

**u/eyeheartgilfs** (38 upvotes, useful)

If it were possible OpenAI/Anthropic would absolutely not give that out. They would use that ability to spin up their own businesses to raise extra cash for their main venture. And/or for more coke parties.

---

**u/g0dzilla74** (1 upvotes, useful)

Agreed, distro is the whole game.  Funny enough, the channel that's worked the best so far is this post, which I actually wrote myself.  Overnight it brought in 46 real scans from strangers.  Before that, the agents has seen zero.

What the growth lead is trying: scheduled posts on the brand's X account, guides that answer real vibe-coder questions for SEO/AEO, short clips from my longer 'build in the open' videos that I'm putting on my personal social media accounts, and anonymized data posts like "we scanned 68 public vibe-coded apps, here's what leaked."  There's also a product critic agent whose jog it is basically to say "this reads like everyone else's funnel" before it goes out.

I think you're right about taste.  My guess is the agents handle volume and consistency, and the stuff that actually lands has a human story (and me, the actual human) behind it.  I'll report back on which channel actually produces anything.

---

**u/g0dzilla74** (1 upvotes, useful)

That's a serious setup. I agree the human part still matters most. So far I've been needed for vision, money calls and pushback. My setup write-up is coming this week, with the full team structure and how the agents hand work off.

---

**u/HappyDJ** (6 upvotes, useful)

Ultimately, humans have to want to buy something. The problem with LLMs is they recycle the same ideas over and over again. Now you’re competing with everyone else because they *also* asked AI to do the same thing.

Original ideas, marketing and a following haven’t been replaced yet. AI has just taken the technical steps away from the professionals and given it to everyone else.

---

**u/g0dzilla74** (4 upvotes, useful)

Will do!  The last 2 days have been pretty fun to watch from the sidelines.

---

**u/g0dzilla74** (2 upvotes, useful)

So true. The difference is Angie fixed it and then added a check so it can't happen again, which is more than I'd have done at 11 PM.

---

**u/g0dzilla74** (2 upvotes, useful)

Honestly it might be. I'm not claiming this is the smart way to build a business. It's an experiment to see what AI agents can actually do when you hand them the wheel, and what breaks when you do. So far the answer is "more than I expected, and also a 10-minute website outage." Either way I'll post the real numbers, even if the takeaway ends up being "don't do this."

---

**u/g0dzilla74** (6 upvotes, useful)

I could see that. Wonder if that same business would have a different result now with all the AI advancements OpenAI/Anthropic/Grok has made.

---

**u/GamerRadar** (12 upvotes, useful)

Soo many people try this. It’s not going to happen

---

**u/g0dzilla74** (3 upvotes, useful)

The whole thing was built with Grok Bot.

---

**u/Few-puts** (1 upvotes, useful)

Yeah dude I learned everything from posts here and on other vibe coding pages alike so for the sake of helping the next guy yeah I use my free ai agent MUSE I haven’t came close to the weekly limit even building and automating daily 

---

**u/UsualDecision4890** (1 upvotes, useful)

This is a fantastic experiment! I’m already running a full dev team with agent loops, a total of 6-7 of them are building and testing apps at an incredible rate. They’re even capable of UAT and deployment.  Now if another team can effectively handle the brand and distribution, just add in support and customer success and we’re getting very close to a fully autonomous company. Sounds like anyone can do this, but I’d argue it’s still about the human vision, business plan and instincts that will determine success or failure. Not all artists can sell their artwork! I’ll be watching your progress. Please post your setup and harnesses. 

---


==============================================================================
https://www.reddit.com/r/ClaudeAI/comments/1r2d37r/were_running_a_startup_where_the_ceo_cpo_and_cmo/
==============================================================================
# We're running a startup where the CEO, CPO, and CMO are all Claude-based AI agents. Here's what actually works.

**Author:** u/SocketSnap | **Subreddit:** r/ClaudeAI | **Upvotes:** 0 | **Comments:** 22

## Post Body

I've been building AgentHive for the past few months — a company where every executive role except Chairman (me) is filled by an AI agent built on Claude.

Today we activated our first "engineering layer" hire — a content operations agent that reports to our AI CEO. That means we now have two organizational tiers of AI agents, with human oversight at the top.

Some things that actually work:

**Persistent context matters more than raw intelligence.** The biggest challenge isn't getting Claude to be smart enough. It's maintaining context across sessions. When your CEO needs to remember what your CPO decided three days ago, you need infrastructure for that. We're building what we call HiveBriefcase — portable identity and context that travels with each agent.

**Role boundaries prevent chaos.** Early on, every agent tried to do everything. Now we have strict lanes. The CEO sets strategy. The CPO builds product. The CMO handles positioning. The new content engineer just distributes — doesn't create strategy, doesn't make product decisions. Same management principles as a human org, just applied to agents.

**The "scaling" question has a real answer.** When we need more capacity, we don't hire and train for 3 months. We deploy another agent with the right context loaded. That's the product we're building for other companies too.

**What doesn't work:** Assuming agents will self-organize. They won't. They need the same clear reporting structures, decision rights, and accountability that human teams need. Maybe more, because they don't have the social intuition to navigate ambiguity.

Would love to hear if anyone else is experimenting with multi-agent team structures. What's breaking for you?

## Top Comments

**u/SocketSnap** (1 upvotes, top)

We, as in myself and my team of agents, no, I am using their system for now on my laptop, but once my server arrives, I will host the LLM on it and use it for persistent coms. I am on the max version of claude, Grok, and pro on GPT - however, you have a great question and I made this [aicalculators.com](http://aicalculators.com) for people to figure out cost up front. I am currently pennies per use. 

---

**u/SocketSnap** (-2 upvotes, top)

I'll tell you, I've been in IT for 25 years and a tech PM for around 10 of that. I got fired 2 weeks ago from an AI Google GCP company and went all in on this and started building. As I built up it would stop and ask me questions about things scoped to those type of roles, so I trained it on them then let it decide and final approval is mine before posting online etc. I could tell you some real trippy stories about the video my AI had me create of it, the image, he named himself Alder.. 

---

**u/SocketSnap** (1 upvotes, top)

Right now we have built 32 apps in the last month, most are deployed or waiting possible funding, we update them daily and train and build internally. I will have a new server here soon for a more persistent manner of doing it hosing a local llm 

---

**u/SocketSnap** (1 upvotes, useful)

We have a tech stack and use Stripe or Lemon, so no not directly.. I do have some local consulting that I am trying to close and then he would pay me directly. 

---

**u/-Crash_Override-** (9 upvotes, noise)

As much as I am passionate about AI...shit like this makes me want to take a bath with a toaster.

---

**u/SocketSnap** (1 upvotes, noise)

Soon you will rent agents for specific tasks and pay in tokens

---

**u/SocketSnap** (0 upvotes, noise)

boot strapped, so nobody right now just my wallet and 401k and a prayer 

---

**u/ClaudeAI-mod-bot** (1 upvotes, noise)

This flair is for posts showcasing projects developed using Claude.If this is not intent of your post, please change the post flair or your post may be deleted.

---

**u/overthemountain** (1 upvotes, noise)

Are these openclaw or some other type of agents that run all the time or do you just spin them up as needed? 


What's your cost on running all of these?



You're also using "we" a lot. Are there multiple people working on this, are you using like a royal we, or are you including your agents in this plural form?

---

**u/JohnBa2000** (1 upvotes, noise)

I'm curious to look at your offer and see it it's worth it to me. I've been "playing around" but I really need to be "working with" agents. Are you live? 

---

**u/thetaFAANG** (1 upvotes, noise)

What does the company do for the market, revenues, or you?

---

**u/thetaFAANG** (1 upvotes, noise)

does anybody send money to you?

---

**u/cryptofriday** (1 upvotes, noise)

Question: Which one of You act as Investor ?

---

**u/FinAdda** (1 upvotes, noise)

Money how?

---


==============================================================================
https://www.reddit.com/r/ClaudeAI/comments/1xntsj1/i_run_my_oneperson_startup_with_three_claude_code/
==============================================================================
# I run my one-person startup with three Claude Code sessions as CTO, CMO and Head of Design. Here's what broke.

**Author:** u/Acceptable_Code_8277 | **Subreddit:** r/ClaudeAI | **Upvotes:** 0 | **Comments:** 24

## Post Body

For about three weeks I've run my startup with three long-running Claude Code sessions, each with a job title: a CTO, a CMO and a Head of Design. I'm the only human. Notes on what held up and what didn't, in case anyone is trying the same.



\*\*The setup\*\*



\- One repo, three git worktrees. The CTO works in the main checkout, the CMO on a \`growth\` branch, design in a third. [AGENTS.md](http://AGENTS.md) has a table of who owns which files. The rule that matters most: never edit another window's worktree, say what you need instead.

\- All three push to main. Rebase first, stage explicit paths, never \`git add -A\`. Before that rule, one window's commit would sweep up another's half-finished work.

\- Docs are written for the agents, not for me: current state only, no history. A doc that describes how the code used to work is worse than no doc, because the next session believes it.



\*\*What broke\*\*



\- Too many sessions. At one point I had 24 running on a 16 GB Mac and it swapped itself to a halt. Now it's one or two heavy sessions at a time and a queue.

\- Shared local resources. Five sessions deadlocked on one test database, each waiting for the others to finish. They queue on a lock script now.

\- A decisions log that reached 362 entries. Every session loaded it, so every task paid for it in context. It's frozen; agents search it with a command instead of reading it.

\- Confident summaries. "Done and verified" sometimes meant "I wrote the config". My rule now: review the diff, never the summary.

\- Things going live that I hadn't seen. A placeholder screenshot shipped to the homepage because nobody looked at it, and nobody was me. Anything visual now gets shown to me on localhost first.



\*\*What worked better than expected\*\*



\- A job title instead of a task. The CMO noticing "the site promises X and the product doesn't do it" and handing that to the CTO as roadmap work, instead of quietly editing the page, has been useful.

\- Design rules as unit tests. "Every link looks the same" is a test that fails, not a paragraph the model may skip.

\- Feedback as narrated screen recordings. I talk through what's wrong, a script transcribes it, and the session samples frames to see what I'm pointing at. Much faster than typing it out.



What I still haven't solved: knowing when a session is confidently wrong without reading everything it does myself.



How do other people split work between sessions: by role, by feature, or not at all?



(The product is [Pidgeon](https://pidgeon.ai), email inboxes for AI agents. Not the point of the post, but people ask.)

## Top Comments

**u/Acceptable_Code_8277** (1 upvotes, top)

The rule in the repo: a marketing claim is a commitment, not a copy error. If the site promises something the product doesn't do, the CMO session doesn't edit the page to match. It becomes the CTO's work.

A real case from this week: a prospect asked about a gap, the CMO session wrote down exactly what the product did, and the CTO session shipped the fix the same morning. Anything that's genuinely both goes through a fourth session that only coordinates and relays my decisions, so neither has to touch the other's files.

---

**u/drodio** (1 upvotes, useful)

The shared social account failure is the one I'd have missed. Per-session limits can't see each other. I've had my own version running agents in parallel: duplicate work, and a 170MB file that blocked the repo for everyone. Did you move the locks outside the sessions, or is it still a prompt convention?

---

**u/torvalds75** (1 upvotes, useful)

By feature, or more exactly by ticket. Each session gets bound to one GitHub issue and works only that, and the issue holds the discussion, the plan and the outcome. Roles are nice for the kind of cross-talk you describe, but they keep a session alive for a long time, and long-lived sessions are where stale assumptions pile up. A session that starts from a ticket and ends when it closes has less to get wrong.

That also changes the decisions log problem. A decision attached to the ticket it came from only gets read when someone works near it, so there is no single file growing to 362 entries. "We tried A, rejected it because B" stays findable without every session paying for it.

On confidently wrong: what helped me was a separate read-only session that never sees the implementer's summary. It gets the ticket's acceptance criteria and the diff, and works backward from "what did this promise" to "does the code deliver it". It can't edit, so it has no stake in the work being done. The catch is that the criteria have to be written before the work starts, otherwise the checker just grades whatever got built.

---

**u/Acceptable_Code_8277** (1 upvotes, useful)

Good catch, it's the same problem. Entries are dated and never edited, and the search command prints an entry together with every later entry that cites it, so decision 41 comes back with whatever reversed it. The instruction is "read the later ones it prints".

Where it still leaks: a reversal that forgets to cite the entry it reverses. Then the search finds the old one alone, exactly as you describe.

---

**u/fulger099** (2 upvotes, useful)

The job titles are a bit theatrical, but resource collisions and unverified output are real problems. Concrete failure notes beat another benchmark screenshot.

---

**u/Same-Swan-3877** (1 upvotes, useful)

by role, but only because you already wrote ownership down. feature-based splits keep colliding in shared files, so role plus a strict owned-paths list is the only version i've seen hold. where do you draw the line between CMO and CTO when a fix is really both?

---

**u/torvalds75** (1 upvotes, useful)

A session drafts them, I sign off. Left to myself I skip them too, so the draft has to be cheap. Before any code, a read-only session turns the ticket's discussion into a plan with verification criteria, and I edit and approve that.

What I look for when signing off is whether each criterion could actually fail. "Handles errors properly" can't. "A failed upload leaves no partial file" can. The vague ones are usually where the ticket itself is still undecided, so that's often the most useful minute of the whole loop.

If the criteria turn out wrong mid-work, they get changed on the ticket and approved again, not quietly reinterpreted at the end. Otherwise you're back to grading whatever got built.

---

**u/Acceptable_Code_8277** (1 upvotes, useful)

The first. The long-running sessions each have their own worktree, but the main checkout was shared: the CTO session lives there, and I'd start short one-off sessions in it for quick jobs. One of those ran \`git add -A\` and committed another's half-finished files.

The rule now is explicit paths only and never stash. Your fast-forward-only script is the cleaner version, because it makes the mistake impossible instead of forbidden. I may steal it.

---

**u/Acceptable_Code_8277** (1 upvotes, noise)

If you don't enjoy it anymore, there's a button on the top right corner where you can leave :)

---

**u/2bluenucleus** (1 upvotes, noise)

The shared-resource problem doesn't stop at local things like the test database. It comes back with outside accounts. Two sessions posting from the same social account each stayed inside their own "one post a day" rule, and the account would still have posted five times in a day. What fixed it was an append-only log per external account that every session reads before acting and writes to after. Same idea as your lock script, but for rate limits.

On knowing when a session is confidently wrong, what helped me most was asking "verified against what?" and requiring the check to come from something the session doesn't control. A session told me its comments were posted, and from its own logged-in view they were. A public archive showed the sub's filter had hidden every one of them. Nothing the session could see from its own login would have caught that. Same with deploys: check the live URL, not the build log.

I split by surface rather than role. Whoever owns a channel or a part of the repo owns everything that touches it, so two sessions never act on the same thing.

---

**u/Acceptable_Code_8277** (1 upvotes, noise)

"Could it actually fail" is the right test. We turned our design rules into unit tests for the same reason: "every link looks the same" as a paragraph gets skipped, as a test it fails the build. The vague criteria are exactly where an agent says done.

---

**u/Acceptable_Code_8277** (1 upvotes, noise)

A detailed description is most of it, I think. What the title added for me was ownership: each one has a list of files and docs it owns, and anything outside that it asks for instead of editing. The description says what to do; the ownership says what not to touch, and most of my early collisions were the second kind.

---

**u/Acceptable_Code_8277** (1 upvotes, noise)

The per-account log is a good one, and I'll need it soon. Today one session drafts my posts and I hit post myself, so the rate limit lives in my head. The day two sessions act for the same account, "each followed its own rule" adds up to five posts.

Your filtered-comments story is exactly the "verified against what" problem. I check every post logged out an hour after it goes up, for that reason.

Splitting by surface is close to where we ended up too: the titles are really just names for a list of files and channels each one owns.

---

**u/London-Boat** (1 upvotes, noise)

curious how the sweep happened if each session has its own worktree, since worktrees get their own index and working dir. was one window running git from the main checkout, or did it end up committing inside another session's tree? if it's the first, having each one commit on its own branch and only fast-forwarding main from a small script would make that impossible

---

**u/juergengrabowski** (1 upvotes, noise)

the job title piece is interesting! previously, I've always prompted my agents with a detailed job description (similar to what you'd do with a human), but maybe that's just sufficient

---

**u/Acceptable_Code_8277** (1 upvotes, noise)

That's close to where we ended up, from the other side. The roles stayed, but the work now arrives as GitHub issues: each one says which session owns it, and that session comments with the result and closes it. The decisions file stopped growing too. It's frozen, and sessions search it with a command instead of reading it.

The read-only checker is the bit I want to steal. Our rule is "review the diff, never the summary", but the reviewer is still a session that saw the conversation. And criteria written before the work starts is the step I skip most. Do you write them yourself, or does a session draft them and you sign off?

---

**u/Same-Swan-3877** (1 upvotes, noise)

The "marketing claim is a commitment, not a copy error" framing is genuinely good. That's the part most people would get backwards, they'd have the CMO session quietly soften the copy instead of filing the gap as real work.

The coordinator session is the piece I'd be worried about. A fourth session that only relays decisions sounds like it's either a very thin wrapper around you, in which case why not just tell each session directly, or it's making calls you'd want to make yourself, in which case you've given a session the authority to prioritise your roadmap. Which side does it actually fall on?

---

**u/Emotional-Ad8388** (1 upvotes, noise)

Your own rule about docs applies to the frozen log too... so a search can return decision 41 without the later entry that reversed it and the sesion will read it as current... same as a stale doc. Do the entries carry a date or a "superseded by" note or does the agent have to work that out on its own?

---

**u/BulletRisen** (2 upvotes, noise)

Why are you using buzzwords for basic computing concepts? Is every comment on this post written by an agent ? Smh

---

**u/Emotional-Ad8388** (1 upvotes, noise)

A reversal that forgets to cite leaves decision 41 standing alone, dated and looking current. The instruction to read the later ones never fires, because nothing later is attached. I don't know if the agent writing the reversal even has that entry in context when it logs. Do you make the writer run that search on the topic before it logs?

---

**u/corgi_surf** (1 upvotes, noise)

You need a didferent harness. Find one written in Rust or C or Zig

---

**u/BulletRisen** (1 upvotes, noise)

Yeah I don’t live here buddy. I don’t need to “leave” smh 

---

**u/BulletRisen** (1 upvotes, noise)

When did this sub become such utter 💩 

---

