# Chapter 1. Day one (March 2026)

## What was I trying to do?

By March, AI had been moving fast for a while, and January had felt like a turning point. Claude Code, Anthropic's coding tool, was suddenly everywhere, including in stories about people who had never written software. I wanted to get my arms around all of it, partly for work and partly for my own education.

I wasn't starting from zero, but it was pretty close. I'd written some Excel macros in VBA many moons ago, and my undergrad and grad information systems programs had a little development work in them. Most of what I knew about software came from standing next to people who were extremely good at it. At Booz Allen Hamilton I led Scrum teams building software for a large health research program, and at Catalyte I managed development teams full of sharp engineers. I picked up a Scrum Master certification and a Security+ along the way. So I knew what good looked like, with security first, tests, documentation and real rigor, and I knew I had never once produced it myself.

The question for day one was small. Could a web app take a handful of documents from an invented hospital case and return a structured review that an expert could react to?

## What did I do?

I did not take a course. I worked through a prompting class that arrived by email, watched a lot of YouTube, and asked Claude to build me a training plan, which was not fantastic. I started anyway.

On March 29, Claude Code and I built the first version. You upload documents, the app sends them to Claude with a long set of instructions, and it shows a structured review that matches documentation errors and holes against regulatory requirements. I tried it on a tiny set of three or four synthetic documents, and I was pretty pleased with how quickly it all came together. It took very little poking to realize I hadn't proved much at all.

That same evening I put it on Railway, partly so my friend could open it on her own laptop, and definitely because I wanted to see my creation out in the world. It was my own little Hello World message, after the first program most new developers write, except mine refused to start until I fixed the port it listened on. On day two, longer reviews started timing out. I asked Claude to research the problem, and I ended up moving from Claude Opus to Claude Sonnet, cutting the extremely wordy prompt I'd started with by about 40%, and raising the server's timeout to 120 seconds. My commit note says "same logic, tighter language," which is generous. It felt like astounding success right up until day three.

On day three, the reviews timed out again. Claude politely suggested that I learn how a web server actually behaves, and the fix turned out to be a different kind of worker and a longer timeout. I also fixed a bug that left the executive summary blank, which is a bold choice for a summary. On April 3, I rewrote CLAUDE.md, the file Claude Code reads at the start of every session to learn what the project is and how to work in it. Then I paused for a few months while work and travel came first.

## What went wrong?

Two things, and I only noticed one of them.

The one I noticed: the first version was built for a demo, not for the length of a real review. Every fix that week was a trade-off I made while at least a little confused. A smaller model, a shorter prompt and a longer timeout all work, but none of them was a choice I made up front. I was trying to follow along rather than just telling Claude to "make it work," which meant a lot of reading to keep up, and it felt like I spent forever on timeouts, some of it making sure I wasn't burning through usage without knowing it.

The one I didn't: one of my first files was named "Untitled," and it held my live API key, the secret that lets the app use Claude on my account. It went to GitHub with the first commit. Nothing flagged it, because I didn't know enough to ask for it to be flagged. I found it six months later, and a later chapter tells that part.

## What did I change?

In March, nothing structural. I had a working demo and no checks. I had set out to follow best practices and build this right and securely, and I've already revealed just how well that was going.

But what did change was how I used the tool. My first CLAUDE.md was 42 lines. By April I'd read enough online about how to brief an AI coding tool that I rewrote it from scratch: what the project is, the stack, how to run it, what not to touch, and what came next. I was learning two things at once, how software should be built and how to use an AI properly in the first place.

## What would I tell another non-coder building with AI?

Whether you're sponsoring a build or doing your own version of this, the short and sweet part is the same. The demo can make the idea look real and even pretty, but it doesn't tell you what will break later. Or even soon. Getting something live took me a day. What makes it hold up came later: tests, security scans, review rules, a written backlog, and an expert who signs off.

So build in best-practice checks from the beginning. And if someone else is building for you, don't ask whether the demo works. Ask what checks exist. Treat the AI's briefing as part of the work, too. A coding tool only knows what you tell it about your project when the session starts, and that document deserves the same care as a statement of work.

## Under the hood

- **Claude and Claude Code.** I'd played around with both ChatGPT and Claude, and Claude felt like the much better fit for natural-sounding language that didn't need much tweaking. Claude Code had also earned real praise in early 2026, from engineers and non-engineers alike.

- **Cursor on Windows.** I ran Claude Code inside Cursor, an AI code editor built on Visual Studio Code. It is a kind of IDE, an integrated development environment, which is the workbench developers write code in. I'd never used one, and a bare terminal window seemed insufficient. A bit of searching pointed me there. Using an IDE also felt more developer-y, which I'll admit was part of the appeal.

- **Python and Flask.** These were Claude's picks, and they made sense to me. Flask is a small, widely used Python framework for web apps. I knew there was a ton of documentation and explainers out there, so I could at least try to follow along and learn what the code was doing.

- **Railway.** A hosting service that takes code from a GitHub repository and puts it online. I wanted my friend to see real progress on her own screen from day one.

- **Claude Opus 4.6, then Claude Sonnet 4.6.** I started on Opus, Anthropic's most capable model at the time. Long reviews took longer than the server would wait, so on day two I moved to Sonnet, which is faster and cheaper. I went back and forth with Claude on the trade-off, and the timeouts decided it.

- **Timeouts and workers.** This was my first real lesson in how a web server behaves. The server, gunicorn, hands each request to a worker and gives up if the worker takes too long. A call to an AI model can run for minutes and spends most of that time waiting. The fix was gevent workers, which can hold many slow requests open at once instead of freezing on one, plus a five-minute timeout. I had Claude explain it to me more than once, and I'm mostly sure I understood both the problem and the fix.

## The check I added

None in March. The first automated check, a scan that blocks passwords and keys from being committed, came in October, after the key turned up. Every chapter after this one has a real answer here.
