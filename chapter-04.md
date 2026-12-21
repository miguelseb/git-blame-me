# Chapter 4. A new computer and an old key (August to October 2026)

## What was I trying to do?

Move to a better computer. That was the whole plan.

By September I had this project, a second one with my friend, and a new job, and all of the development lived on a MacBook Air that stopped working every time I closed the lid. Some of the work was slow on it too. So I bought a Mac Mini, a small desktop that stays on all day, and set it up so I could reach it from my iPad or phone and it could keep working while I was on a plane or running around.

## What did I do?

On September 26, I saved everything and moved the project over.

The first sign of trouble came that same evening. A clean install on the new machine wouldn't start, because a library the app depends on had never been pinned, meaning fixed to a specific version, and the new machine had fetched a newer one. I fixed that and didn't think much more about it.

Two weeks later, on October 11, I asked Claude Code to look the project over on the new machine. It flagged a file called "Untitled" at the top of the project. The file held my live Anthropic API key in plain text, and it had been there, and on GitHub, since my very first commit on March 29.

My reaction was roughly "oh shit." The repository was private the whole time. Everything was built and tested on invented cases, and no real patient records went into any of it, so there was nothing real to get to. But a live key can certainly still run up a bill. I checked the usage in the Anthropic Console, didn't see anything that wasn't mine, and rotated the key, which means replacing it with a new one so the old one stops working.

I left the old key in the project's history. GitHub's guidance is that once a secret has been revoked or rotated, rewriting history generally isn't needed, and it recommends that step only for things that can't be rotated, like personal data. By then the key was just a string of characters that opened nothing.

The scanners went in that same afternoon. More on those below.

## What went wrong?

The key was my mistake, made on day one. I committed the file, and nothing was in place to catch it.

That isn't the part that bothers me, though. Ten weeks earlier, on August 2, an audit I had asked for came back with one finding at the top of its list: the project had no automated security scanning at all. Nothing looking for leaked secrets, nothing looking for risky code, nothing watching for outdated libraries. It rated the fix as small. It also pointed out, helpfully, that my other project already had all of it. I wrote the finding into the backlog, and then the late summer went to that other project and to a new job, and it slid down the list.

So the tool that would have caught the key spent ten weeks on my to-do list while the key sat in my repository.

The same review turned up two smaller problems.

The first was a fix that had never been switched on. In July (Chapter 3), I had hardened the session cookie, the small piece of data that keeps you signed in, so that browsers would only send it over an encrypted connection. The code was written, tested, and documented. But it depended on a setting in the hosting service, and although my own documentation listed that setting as required, nobody had ever set it. Nobody being me. For about eleven weeks, the protection existed everywhere except where it mattered.

The second was everything the old laptop had been quietly covering for. Besides the unpinned library, my local version of Python was newer than the one production runs, and a log file of about 36,000 lines had been riding along in the repository since March. None of it was dramatic. All of it was invisible until something forced a fresh start.

## What did I change?

Four things, all on October 11.

- The key was rotated and the file removed.
- Secret scanning and code scanning were added, which closed the August finding ten weeks late and in a single afternoon.
- The missing production setting was turned on, and the rest of the production settings were checked against what the documentation said was required.
- The library was pinned, and my local Python was rebuilt to match production, with the full test suite passing before I trusted it again.

## What would I tell another non-coder building with AI?

When a review hands you a finding, put a date on it that day. Mine was a small fix, and I let it sit for ten weeks right next to the problem it was meant to catch.

Check that the thing is running, not that it's written down. My July fix was documented, tested and off. Ask the AI to show you the setting itself in the live system.

And ask for a fresh look on purpose. A clean install on a new machine found more in a day than months of careful work on the old one, because it didn't inherit anything. You don't have to buy a computer to get that. You can ask for the project to be set up from scratch somewhere else and see what breaks.

What I took from all of it is that there is a lot of complexity in security, and that I needed to pay closer attention, ask better questions and do more research, both on my own and with Claude.

## Under the hood

- **A Mac Mini that stays on.** I chose a dedicated machine because long-running work shouldn't depend on a laptop lid, and because I had several projects by then. I reach it remotely from an iPad or my phone.

- **Pinning.** A project lists the libraries it depends on. If the list doesn't say which version, each fresh install takes the newest, so two machines can run the same code and behave differently. The library that broke had only been pulled in indirectly, by another library, so it had never been on my list at all. It is now, with a version.

- **Rotate, don't rewrite.** Rewriting history has side effects, and the key would still exist in any copy made before the rewrite. Rotation makes the old value worthless everywhere at once.

- **gitleaks and Semgrep, twice.** gitleaks is an open-source tool that scans for secrets such as keys and passwords. Semgrep scans code for patterns that tend to be risky. Both run on my machine before a change is saved (a pre-commit hook), and again in GitHub Actions on every pull request, so the check doesn't depend on my machine being set up correctly. A separate job scans the project's entire history. I didn't design this arrangement. It was adapted from my other project, which is exactly what the audit had suggested.

- **What the first runs found.** The history scan found one secret in 103 commits, and it was already dead. Semgrep's first run came back with ten findings in seven files, none of them a leaked secret, and several in places I wouldn't have known to look. One example: my automated workflows referred to the outside tools they use by version tag, and a tag can be moved to point at different code. GitHub recommends pinning them to a full-length commit SHA, the exact fingerprint of one version, so that is what they use now.

- **Dependabot, with a waiting period.** Dependabot is GitHub's tool that opens a pull request when a library I depend on has a newer version. Mine checks weekly and waits seven days after a release before proposing it. GitHub calls this a cooldown, and it applies to routine version updates, not to security updates. Semgrep flagged the setting as missing on the first run, which is how I learned it existed.

- **Background jobs.** The same day, analysis moved to a background job with a status page. A full analysis takes several minutes, and the browser connection was dropping before it finished, even though the analysis itself succeeded.

## The check I added

- Secret scanning and code scanning before every commit, again on every pull request, and across the full history.
- Libraries pinned, with automated pull requests when they fall behind.
- Production settings checked against the documented list and brought in line.

One footnote. Having checks run on every pull request is not the same as a failing check being able to stop a merge. I assumed it was. That turned out to be its own chapter.
