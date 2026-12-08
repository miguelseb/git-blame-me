# Chapter 2. Encoding an expert (April to July 2026)

## What was I trying to do?

Get my friend's judgment into the system.

She's a forensic psychiatrist. After a patient dies or is seriously harmed in a hospital, she reviews the record and asks what should be in it and isn't, and whether help came in time. My first version could summarize a record. It could not read one the way she does, which pretty much made it a summarizer with good manners.

## What did I do?

First, I did it in the wrong order. I shipped the first version on March 29 and sat down for our first recorded interview on April 17, nineteen days later. So the system had opinions about her work before she had explained it to me.

Then I did the one part of this project I already knew how to do. I can't write code, but I've spent years in consulting learning how experts work, and the method isn't especially complicated. You sit with them, write down how you think they approach the problem, hand it back, and let them tell you where you're wrong. Then you do it again. We recorded six long conversations, starting in April.

After the first one, I wrote up her method as I understood it and sent it to her to correct.

That same month I wrote a work plan with one rule above the rest: her name goes on every report, so nothing ships until she has reviewed it. I also started a habit I've kept ever since, which is drafting the instructions for the AI in the Claude chat app, reading them over, and only then handing them to Claude Code to build.

Then I paused for a few months while work and travel came first. The code sat still. The conversations didn't.

## What went wrong?

Two things, both mine.

**My notes were wrong.** A few weeks after that first interview, the write-up came back with tracked changes and a comment in the margin. I had been sure I had it. Each edit marked something I'd gotten wrong or left out, a place where my summary had drifted from what she actually does. I can't show the edits here, because they are her method. Obviously, I'm no expert in forensic psychiatry. But if I couldn't say her approach back to her well enough for her to agree with it, the system would learn my version of her expertise, and nobody had asked for that.

**I was answering the wrong question.** I had built the first version around the legal test for malpractice, which is the question a lawyer asks. Over the interviews, she made clear it wasn't the question that mattered most. The better goal was broader: help hospitals take better care of their patients, with an expert review that shows where care fell short.

Even then, I didn't let go cleanly. On July 14, I rewrote the system's instructions from her corrections and still added a legal section to every report. I took it out the next day. Three days after that, I rewrote the instructions again, this time around the new goal.

## What did I change?

I changed what counts as the source. My notes stopped being the record of her method. Her corrections became the record, and I rebuilt the instructions from them.

I changed how changes get made. From July, every change of substance went through a pull request, a proposed change that sits apart from the live code until it's reviewed and merged.

And I turned April's rule into software. Since July 21, the app won't show a finished report until she has reviewed it.

## What would I tell another non-coder building with AI?

Don't trust your notes. Hand your summary back to the expert and ask them to mark it up. The markup is worth more than the interview. Then do it again.

Ask whether you're solving the problem they would solve, or the one that was easiest to describe. Mine was the second, and it took several conversations and one deleted report section to see it.

When a rule really matters, don't leave it to good intentions. Put it where nobody can skip it.

And talk to the expert before you build. I didn't, so part of what she corrected was already baked in.

## Under the hood

- **Chat to plan, Claude Code to build.** I write and argue over the instructions in the Claude chat app, then give Claude Code the finished version. Plenty of people work this way. What I learned running it is that the chat is where I catch my own misunderstandings before they turn into code.

- **One long prompt for her rules.** At this stage, her method lived in a single long set of instructions that went to the model with every case. That made it easy to revise after each conversation, and I revised it a lot. A later chapter covers what that approach couldn't guarantee.

- **Postgres, added July 15.** Until then, the app read a few documents, held them in memory, produced a review and forgot everything. That was fine for testing whether the idea worked at all. Once it did, and my friend was excited by what she saw, building it for real meant remembering things. Postgres is a widely used open-source database. I added it to my Railway project and reach it through SQLAlchemy, a Python library that lets code work with the database without hand-written SQL. Every change to the database's structure arrives as a small, versioned migration script, so the data has a history I can trace, the same as the code.

- **Assembly, not invention.** I had an understanding before this that a lot of modern software is put together from pieces other people have already built and tested: hosting, databases, logins, security. But I hadn't understood how true that was or how useful. Not trying to build things on my own meant I started from pieces that were already tested, with documented answers on security.

- **Pull requests, alone.** GitHub won't let the author of a pull request approve it, so I review and merge my own. That maybe isn't exactly best practice, but there's no other version of this for a team of one. I did it on purpose anyway, because I wanted the structure and the written record that good teams keep. Automated tests have run on every pull request since July 23. (Whether a failing test could actually stop a merge is a separate question, and one I got wrong for months. More on that later.)

- **The review gate, July 21.** The app checks who you are on every page, and a report stays hidden from everyone except admins until she has reviewed it. Depending on people not to do something is one step. Making sure they can't, with a built-in control, is better, and with this much reputational risk I wasn't willing to gamble on a lesser standard.

## The check I added

The review gate. Since July 21, nobody without admin access can see a finished report until she has reviewed it.

A second habit came later: every rule the system applies is labeled as either her words or our reading of them. That way I can't quietly promote my interpretation into her rule.
