# Chapter 3. Making it real (July 2026)

## What was I trying to do?

Turn a demo into a real system. By mid-July my friend had seen enough to want the real thing, and so did I, which meant the app had to remember its work, know who was using it, and keep a report out of sight until she had reviewed it.

I was also trying not to become a cautionary tale. I'd been reading a lot about vibe-coded apps, the ones built by telling an AI what you want and accepting the code generated in minutes without really reviewing it, and about how often security gets skipped along the way. I really didn't want to become that guy.

## What did I do?

I asked for research before I asked for code. On July 15, I added a database so reviews were saved, and before accounts went in I asked Claude for research and recommendations on how to build access control properly. One of the proposals was to do it in six small steps, each finished and checked before the next, and I picked that one for the deeply technical reason that it's the way I think. So on July 21 the app got accounts, roles, an audit log (a record of who did what) and the review gate from Chapter 2.

On July 22, I made one file, BACKLOG.md, the only place where open work, finished work, abandoned work and decisions get written down. That one was my idea, borrowed from years around agile teams and their story backlogs. I didn't know whether or not it was best practice. I was just afraid that anything else would get messy.

Then came two days of security work. I did some reading of my own, asked Claude to do more, and worked through the best of it: protection against forged form submissions, a lockout after repeated failed logins, a way to deactivate accounts, a fuller audit log, and a required confirmation on every upload that the documents are invented or de-identified. Everything was built and tested on invented cases. No real patient records went into any of it.

By July 23, GitHub Actions, GitHub's automation service, ran the test suite on every pull request. On July 26 and 27, I built the review loop with my friend in Notion.

Written out like that, it's a very tidy list. The middle of it was not tidy at all.

## What went wrong?

Several things, and one of them is the reason this chapter exists.

On the evening of July 23, two days after the logins went in, mine stopped working on the live site. I asked Claude Code for a password reset and told it to find the cause first, not to just declare it fixed. Its answer was pretty thorough. The table of users was empty, the database had never been reset, and the table itself had only existed for two days, so, it concluded, nobody had ever created an account on the live site and I was probably remembering the copy of the database on my own computer. Claude Code, very politely, had diagnosed my memory as the problem.

It didn't completely make sense to me that accounts I remembered had simply never existed. But I created two new admin accounts anyway, for reasons that are still a bit mysterious to me, typing the passwords myself so they never passed through the AI. That was careful of me. It was also the wrong database.

I stayed uneasy, and the next morning I asked about a build-failure email from Railway, my hosting service, which had arrived about ten minutes after that confident write-up was saved. That's what surfaced it. It turns out that two copies of my app were running, both built from the same code, each with its own database, and Claude Code had been connected to the one nobody used. Every fact in its answer was true of the database it had looked at. The real one had two admin accounts in it all along. So I had been right, the AI had been accurate, and between us we had fixed nothing at all.

I still don't know how the second copy got there. I don't remember creating it, and the record doesn't say.

The rest were smaller, and they were all mine:

- For six days in July, between adding the database and adding logins, a saved review could be opened by anyone who had its address. They were reviews of invented cases, and the gap closed on July 21, but nothing had flagged it. Including me.
- The day I shipped the login lockout, logins on the live site broke for about twenty minutes, because the new code had deployed without the matching change to the database's structure. So the feature that locks people out worked a little too well.
- An audit found a live GitHub access token sitting in plain text in my local git settings. It had been noticed a day earlier and not acted on, and I don't remember how it got there.
- On July 24, a change of about 180 lines went straight into the live code with no pull request, because it had been tested and looked low-risk.
- During the cleanup of the two copies, the real database's password was printed in full to my terminal. It has since been rotated.

## What did I change?

The wrong write-up is still in the backlog. It carries a note at the top saying its conclusion is wrong, and the correction sits directly above it. I'd like to call that a principle, but I asked for it because, right then, I wasn't sure what should be rewritten and what shouldn't. Corrections have stayed visible ever since.

The duplicate was deleted, but only after I gave a separate, explicit OK for that one action, because a deleted project doesn't come back. There is one copy now, and one place to look.

Database changes now run automatically before each new version goes live, and a health check makes a real round trip to the database, so a version that can't reach its data doesn't replace one that can.

I revoked the token and switched to SSH, a key-based way of connecting to GitHub.

And the pull request rule lost its wiggle room. The old rule let "small, safe fixes" skip review, which meant somebody had to decide in the moment what was small and safe, and my years around developers told me that was a slippery slope. The running joke is "it works on my machine," and I didn't want that habit starting with me. So the new rule doesn't need judgment. Documentation-only changes and one-file, single-purpose fixes can skip a pull request. Everything else goes through one, no matter how well it was tested. Verification isn't a substitute for review.

## What would I tell another non-coder building with AI?

An AI can be right about everything it looked at and still be looking at the wrong thing. The answer I got was confident, well-evidenced and wrong, and it came with a perfectly reasonable explanation for why my own memory was the mistake. When the AI's explanation doesn't fit what you know, don't keep fixing. Ask exactly what it examined, and stop until you know what's true.

Write rules that don't need judgment. Yours gets messy, and so does the AI's.

And before a big build, ask for research and options first.

## Under the hood

- **One database per project.** Each of my two Railway projects had its own Postgres database. That's why the duplicate could look healthy and still be empty: same code, different data.

- **Flask-Login and Flask-WTF.** Two widely used add-ons for Flask. Flask-Login tracks who is signed in. Flask-WTF adds protection against cross-site request forgery, an attack that tricks a signed-in user's browser into submitting a request the user never intended.

- **Lockout stored in the database.** The app runs as more than one worker process, and they don't share memory, so a failed-login count kept in memory would be wrong. It lives in the database, where every worker sees the same number.

- **The timing fix.** The login page answered measurably faster for an email with no account than for a wrong password on a real one, which would let someone work out which emails had accounts. The fix was to run the same slow password check either way. Padding every response to a fixed minimum time would have slowed every legitimate login for little gain.

- **Migrations before deploy.** Railway's pre-deploy command runs once, in its own container, before the new version starts. If it fails, the deploy stops and the previous version keeps serving.

- **Notion for the review queue.** I needed a more structured way to pass work to my friend. I'd used Notion before, it was easy for her to pick up, I could set it up cleanly on her phone, and it alerts her when something needs her.

## The check I added

Three, all from that week:

- A pull request rule with fixed criteria, so nobody, human or AI, decides in the moment whether a change is small enough to skip review.
- A health check and automatic database updates on every deploy, so a broken version can't quietly replace a working one.
- And a single hosting project, with my local tools pointed at it. The next time anyone asks what the live site looks like, there is only one place to look.
