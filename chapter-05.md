# Chapter 5. So much for housekeeping (October 2026)

## What was I trying to do?

Housekeeping, mostly.

Railway, my hosting service, had announced that it would stop reading the small settings file my project used, railway.json, on December 1. Its replacement is an approach called infrastructure as code, where one file describes the whole setup of a service. There was a tool for making the move and a deadline for doing it, so I shrugged and put it on the admin list.

The real work that month was the report. My friend, the forensic psychiatrist whose judgment this whole project depends on, was about to review it, and I wanted a version clean enough to put in front of her.

I definitely didn't plan for investigating a potential security breach.

## What did I do?

I approved a plan to move the settings with Railway's tool. The plan included a dry run, which shows you what a change will do without doing it. I'd love to say that was my idea, but it was Claude's, and the rest of the instructions treated the move as safe because that's what I assumed it was.

The dry run said that the change would delete six of the service's stored settings, including the Anthropic API key I had only just replaced (Chapter 4) and the address of the database. It would also have disconnected the service from GitHub. Claude Code stopped right there and thankfully applied nothing.

The report went less cleanly. On October 18, my friend reviewed two versions and told me that neither was ready. She proposed a different outline, so I rebuilt the report around it and started reading the output by hand. Every time I found a problem, I tightened the prompt and ran it again.

Then, on October 21, Railway told its customers about a security incident and asked them to replace the secrets they kept with it. I had three: the API key (again), the database password and the app's own secret key. I replaced all of them.

## What went wrong?

Three things, and two of them were mine.

**I called a change to a live system routine.** It turns out that the tool was doing exactly what it was built to do. Under the new approach, the one file is supposed to describe everything about the service, so anything the file doesn't mention gets removed, and mine didn't mention any of it. I did understand the list when I read it. I still worked through it with Claude, and the short version is that every setting I had ever made by hand on that service was something this tool would have undone.

**The report kept inventing things, and I kept editing the prompt.** Each round of reading turned up a different kind of error. A finding would appear twice. The same finding would be rated more or less serious from one run to the next. Dates were subtracted wrong, working notes leaked into text meant for a reader, and a nurse practitioner was promoted to "Dr." Then, more than seven rounds in, a report stated a specific number that appeared nowhere in the documents. When it was traced, it had come from our own prompt. That was the final straw for me. My initial design was quite flawed, and I needed to rethink the whole thing.

**One key was doing two jobs.** The breach itself was Railway's, and Railway has published its own account of it. Mine was the part that made the cleanup harder. When I replaced the leaked key on October 11, I put the same new key in two places, the live app and my own computer, because it was the quickest fix on a day when the goal was to kill the old one. Ten days later, replacing it for the live app would also cut off the test runs on my own computer, mid-run.

## What did I change?

- We dropped the migration. Claude Code made a much narrower change that set exactly three settings directly on the service and touched nothing else. The rejected approach went into the project's standing instructions and its backlog, along with the reason, so that a later session doesn't see the same deadline and helpfully try it again.
- I set a rule that nothing containing an invented fact goes to my friend, and I stopped tuning. Between research of my own and working with Claude to investigate what was happening, I came to understand that sending a model a more complex prompt is not enough. How much text it has to hold at once (its context window), how complicated the request is, and the way a model builds a response all feature prominently. There was a larger design question to answer. I can describe the answer only in general terms here: the model is no longer where the facts come from, and code checks quotes, dates and numbers against the documents.
- Production and my own computer now have separate API keys.

## What would I tell another non-coder building with AI?

Make the tool show you what it is about to do before it does it, and then read the list. I only had a list to read because Claude had put a dry run in the plan.

Treat a quick fix as a note to come back. Sharing one key was fine for an afternoon. I left it for ten days, and found out why that mattered on the day I had to replace it.

And when the same kind of fix has failed several times, stop and ask whether you're fixing the right thing. I tightened a prompt more than seven times before I asked for research on the design.

## Under the hood

- **Dry run.** Railway's migration tool produces a plan of what it will change and what it will remove before anything is applied. A plan only helps if someone reads it. Claude Code did.

- **Infrastructure as code.** A file describes what a service should look like, and a tool makes the live service match. The appeal is that the file becomes the single source of truth. My service had grown by hand, one setting at a time, and none of that was in a file. For one small service, the settings now live on the service itself.

- **A written rejection.** Each Claude Code session begins with a fresh context and reads the project's instruction file at the start. A decision not to do something has to be written there, with the reason, or the same deadline will prompt the same idea.

- **Replacing three secrets.** Rotating a secret means replacing it with a new one so the old one stops working. The new API key was created through browser automation, so its value never appeared in a chat. The database password went differently. A permission safeguard blocked the automated change, so I reviewed a script and ran it myself, which I think was the right place for a block.

- **The unfamiliar logins.** Two sign-ins from addresses I didn't recognize turned up during the cleanup. They were mine, from my phone, through its VPN, which routes traffic through another network and changes the address a site sees. I had been pretty sure there was nothing suspicious. It was still a bit of a relief.

- **What was there to take.** Everything was built and tested on invented cases. No real patient records went into any of it.

- **Seven rounds.** I had treated each error as a sentence missing from the prompt. The errors kept changing kind from round to round, which told me the prompt was the wrong place to fix them.

## The check I added

- A dry run before any change to the live service. It's a standing rule now.
- Rejected approaches are written down, with the reason, in the files every session reads.
- Separate API keys for production and for my own computer.
- Nothing with an invented fact goes to my friend. At first I enforced that by reading every line. The work to enforce it in code started the same week.

Knowing whether that last rule is holding takes measurement, and that's the next chapter.
