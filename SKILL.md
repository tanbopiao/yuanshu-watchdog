---
name: yuanshu-watchdog
description: 网站外部拨测看门犬：每 5 分钟检测站点可用性，故障自动开工单，恢复自动关闭。
---

# 网站看门犬（yuanshu-watchdog）

当用户要持续盯一个网站是否可访问、宕机后自动建单、恢复后自动关单时使用。外部拨测视角，不需要目标站配合。

## 用法

```bash
python3 watchdog.py --url https://example.com --interval 300
```

## 输出说明

拨测记录与工单状态变化（open/close）；「如实边界」见 README：只报外部可见现象。
