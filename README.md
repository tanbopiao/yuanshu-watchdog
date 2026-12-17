# yuanshu-watchdog

[中文](README.md) | English

> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
火斗云智AIOS网站（https://yuanshu.huodouai.com/）的外部看门犬：跑在 GitHub Actions 上，与服务器、其他监控体系完全独立，作为兜底监控层。


## Agent 一键接入

给智能体/Agent 用的最短路径：

```bash
# 1. 安装
git clone https://github.com/tanbopiao/yuanshu-watchdog.git && cd yuanshu-watchdog

# 3. 验证（从源码克隆本仓后）
# 见 README 快速开始
```

完整自装手册（环境确认 → 安装 → 接入方式 → 验证 → 常见问题）见 **[docs/agent-setup.md](docs/agent-setup.md)**；何时用哪个组件见根目录 `SKILL.md`。
## 用法

- 每 5 分钟自动拨测一次网站；连续两次失败（间隔 60 秒）自动开一张 `outage` 工单，仓库通知会推送到邮箱/App。
- 网站恢复后自动在工单留言并关闭。
- 手动自检：Actions → watchdog → Run workflow，填一个必失败的 URL（如 `https://selftest.invalid`）可走一遍报警链路。

## 如实边界

- GitHub 定时任务不保证精确到点，高峰期可能延迟十几分钟，作为兜底层可接受。
- 只测「对外 HTTP 是否可达」，不判断具体哪个服务出问题。
- 依赖 GitHub 自身可用性；若 GitHub 与目标站点同时故障，本看门犬失效（概率极低）。

## 致谢

灵感与判定口径参考了 check-host.net 多节点拨测与 Healthchecks.io 死人开关的思路；由灵光（Lingguang）代建，2026-11-30 火斗云智AIOS服务器假死事件后设立。

## Skill 封装

仓库根目录带 `SKILL.md`（Agent Skills 格式）：name/description 前言＋用法与输出说明，可直接挂入支持技能的智能体。

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope 作品页</a></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is yuanshu-watchdog?**
yuanshu-watchdog (yuanshu-watchdog) — 火斗云智AIOS网站（https://yuanshu.huodouai.com/）的外部看门犬：跑在 GitHub Actions 上，与服务器、其他监控体系完全独立，作为兜底监控层。. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
