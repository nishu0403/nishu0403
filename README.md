![Nishant Pandey. I build tools for students in Nepal and the plumbing underneath them.](assets/banner.svg)

Year 2 BSc (Hons) Computer Systems Engineering, University of Sunderland at ISMT College, Nepal. Full-stack and DevOps direction. Open to remote internships, junior roles, and freelance work.

I build backend APIs and the Docker/CI plumbing around them. I'm learning React properly instead of pretending I already know it.

![Proof so far: DeadlineDai 67 of 67 tests live, Chowkidar 24 overnight passes with Sonar gate passed, 21 of 21 Chowkidar tests](assets/stats.svg)

## Selected work

**[DeadlineDai](https://deadlinedai.onrender.com)** · live · 67/67 tests
Hackathons, internships, and open-source programs for Nepali students, with deadlines in Nepal time. Every card answers the question listings usually hide: can someone in Nepal actually apply, and how would they get paid? I built it after nearly applying to final-year-only internships and learning PayPal can't receive money in Nepal. Those traps belong on the card, not in the fine print. 26 hand-checked listings so far, 22 open and 4 expired at the Dec 30 sweep. The China and Bangladesh government scholarships closed Dec 30 at 4:00 PM Nepal time and the card now says so instead of quietly staying open, which is exactly why the sweep exists. On Dec 26 a live checker sample exposed three flag gaps, so I fixed them and the suite went to 67. On Dec 24 I added a "check before you pay" checker behind it: paste a consultancy pitch and it flags the exact phrases that should stop you, with a STOP, CAUTION, or UNKNOWN verdict. It never says "safe" — a text scan can't know that, and pretending otherwise is how students lose money. The paste box is on the homepage now. What it still can't do is verify a consultancy's registration or an institute's accreditation, so those stay UNKNOWN in the verdict instead of getting a fake green light.
Honest limits: free hosting sleeps, so first load can take about 50 seconds. Deadline-alert signup exists but emails aren't sending yet. The database isn't persistent yet, so that's next before I push it to more students.

**[Chowkidar](https://github.com/nishu0403/chowkidar)** · WeMakeDevs Night Shift · 31/31 tests
An overnight watchman for my own repos. Every 15 minutes it checks my live site, GitHub CI, and deadlines closing within a week. There's a README check too, but it only runs when `WATCH_DIR` points at a local clone — I never set that overnight, so it has not run for real yet. Deterministic checks gather evidence first; two local agents (Ollama qwen2.5:3b) only explain it, and an unknown check can never read as a quiet night. Honestly, the reviewer agent often got it wrong overnight, including denying two timeouts that were in its own evidence. The findings come from the checks, not the model, which is why the report still told the truth. My GPU crashed the model with a CUDA error, so it runs on CPU, and a pass still finishes in well under a minute. Kill it mid-pass and re-running with the same ID resumes from checkpoints; that saved my first real pass. Then it ran the full shift while I slept: Dec 22, 9:27 PM to Dec 23, 3:27 AM Nepal time, 24 passes, 0 failed, on commit `5779ac3`. Problems were flagged in 2 of 24 passes: at 9:42 PM the GitHub CI request failed, so the real CI state was unknown, and at 11:12 PM the site and deadline requests timed out. I haven't confirmed either cause — my brother caught me calling it a cold start before the judges could. SonarQube quality gate passed on commit `1eed044`; the commits after it are README and run reports only. Built for Night Shift, but I didn't submit it before the Dec 23 deadline. The repo and the overnight logs are public anyway. On Dec 28 I merged an MCP server into it, seven tools over stdio with no dependencies, and the suite went to 31 tests.

**[agent-skills](https://github.com/nishu0403/agent-skills)** · experimental · 78 tests locally, no users yet
Six Agent Skills for AI coding agents, built Dec 27 after my brother caught claims in Chowkidar that my own repo did not back. The two leads are evidence-audit (check every public claim against primary evidence) and mcp-security-audit (scan MCP tool descriptions before giving an agent write access). Honest status: 78 tests pass, CI is green on Python 3.9, 3.11 and 3.13, trigger routing was only checked in a blind simulation by one model, and it has not run inside a live Claude Code or Codex session yet. Still zero users, which is the number that matters. I am looking for the first five people willing to try one skill on real work and tell me where it gave bad advice. [Tester thread is open](https://github.com/nishu0403/agent-skills/discussions/1).

**Recipe Collection REST API** · 25 tests
Node, Express, SQLite. Full CRUD, Jest + Supertest, API docs. Coursework-sized, but tested like I meant it.

Smaller builds: Hugo site through GitHub Actions and Netlify CI/CD, a PHP/MySQL esports tournament system, a C# car-rental app, WordPress under Docker Compose.

## Open source

- **Docker templates** · [Casz4/Docker-templates-4-beginners- #21](https://github.com/Casz4/Docker-templates-4-beginners-/pull/21) · merged Dec 25. A Node/Express + PostgreSQL starter for beginners: healthchecks on both services, app waits for the database, no real secrets committed. The maintainer's review caught two things I'd missed, a fallback database URL pointing at localhost inside Docker and Postgres bound to every interface. Fixed both the same morning and it merged that afternoon. Small repo, real review, my first merged PR.
- **Docker** · [docker/docs #27013](https://github.com/docker/docs/pull/27013) · closed Dec 23, not merged. I redirected a retired cheatsheet PDF URL that 404s; the maintainer closed it as not planned — the file was removed intentionally, so the 404 is the intended answer. One line, checks green, still the wrong fix. Lesson I paid a day for: ask whether the maintainer wants the change before building it. First contribution to a company that size, and I'm not dressing a closed PR up as anything else.
- **Vercel** · [vercel/ai #26627](https://github.com/vercel/ai/issues/26627) · claim posted, waiting on a maintainer before I open the PR. Their contributing guide asks for that order, so I'm following it. The fix is ready on my side.
- **Grafana** · [grafana/k6-jslib-testing #115](https://github.com/grafana/k6-jslib-testing/pull/115) · open, not merged. Adds a `toBeInViewport()` locator assertion for k6 browser tests. The issue had a stale claim on it, so I asked first and the claimer released it. Then I ran the real browser suite, 6 of 6 cases passing on k6 v2.4.0, before opening the PR on Dec 30. I signed Grafana's CLA on Dec 31. Now it waits on a maintainer review and workflow approval. Open is not merged, and I'm not counting it until it is.
- **AWS** · [aws/aws-durable-execution-sdk-python #1043](https://github.com/aws/aws-durable-execution-sdk-python/pull/1043) · open, not merged. Every invocation could wait up to 100 ms to end because `stop_checkpointing()` never woke the checkpoint thread. The fix enqueues the wake signal that already existed, with a deterministic test that patches the poll to 60 seconds so completion proves the wake worked. 2,403 tests pass and CodeBuild is green on the current head. No maintainer review yet. A reviewer caught a typecheck failure in my first submitted version that my PR text had claimed was passing. Fixed, and the correction is in the PR where anyone can see it.
- OWASP Nest is my GSoC 2027 target. Early days there.

## Bug hunting, just started

Set up Dec 22: PortSwigger Academy, Burp Suite, HackerOne and Bugcrowd accounts. 4 SQL injection labs solved so far, which mostly taught me how much I don't know yet. Labs first, in-scope targets only, no programs joined until the basics stop being new.

## Skills

![Skills by area: backend, DevOps, frontend](assets/skills.svg)

## Now

Waiting on maintainer reviews for the Grafana and AWS PRs, finding five real testers for agent-skills, DeadlineDai's persistent database and working deadline alerts, and more PortSwigger labs. Submitted is not merged. I update this page when reality changes, not when I feel like it has. I applied for pandeynishant.com.np on Dec 24, the registry sent it back Dec 25 for a missing cover letter, and on Dec 26 I let it go to reapply later instead of chasing it. The portfolio site is built and waiting. nishantpandey.com.np was already taken by another Nishant Pandey, which is fair enough. United Hacks V8 in January, DeveloperWeek after that. DSA practice when classes allow, which is less often than I'd like.

## Contact

[LinkedIn](https://www.linkedin.com/in/nishant-pandey-a45998280) · [GitHub](https://github.com/nishu0403) · pandeynishant255@gmail.com

Hiring for remote full-stack or DevOps work? My inbox is open.

> If a number on this page is wrong, I want to know. I check my work against reality, same as my football predictions.
