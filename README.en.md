# yuanshu-watchdog

[中文](README.md) | English

An external watchdog for the Yuanshu website (<https://yuanshu.huodouai.com/>): runs on GitHub Actions, fully independent of the server and other monitoring systems, serving as a last-resort monitoring layer.

## Usage

- Probes the website automatically every 5 minutes; two consecutive failures (60 s apart) automatically open an `outage` issue, with repository notifications pushed to email/App.
- When the website recovers, a comment is automatically left on the issue and it is closed.
- Manual self-test: Actions → watchdog → Run workflow, with a URL guaranteed to fail (e.g. `https://selftest.invalid`) to exercise the full alerting chain.

## Honest boundaries

- GitHub scheduled workflows are not guaranteed to run exactly on time; delays of ten-plus minutes at peak are possible and acceptable for a last-resort layer.
- It only tests "is external HTTP reachable"; it does not diagnose which specific service failed.
- It depends on GitHub's own availability; if GitHub and the target site fail simultaneously, this watchdog fails too (extremely unlikely).

## Acknowledgments

Inspired by the multi-node probing of check-host.net and the dead-man's-switch approach of Healthchecks.io. Built with Lingguang's assistance, established after the 2026-11-30 Yuanshu server hang incident.

## Skill packaging

The repository root ships a `SKILL.md` (Agent Skills format): name/description front matter plus usage and output notes, ready to mount into any agent that supports skills.

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">ModelScope profile</a></p>
<!-- PORTAL:END -->
