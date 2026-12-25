# 1837620622/apple-watch-health

⭐ 13 · Python · GPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/1837620622/apple-watch-health) · 个人维护 · 中文 README

**给 iPhone 用户的免越狱改定位与国行手表高血压通知解锁工具**

纯本地 USB 运行的跨平台命令行工具，提供两大场景：一是通过官方开发者调试通道对 iPhone 全局模拟定位，支持城市名解析、GCJ-02/BD-09 坐标纠偏、微幅漂移与 GPX 轨迹回放，含后台保持与自动重连；二是通过 iAP2 外置 MFi 硬件 GPS 通道为国行 Apple Watch 推送异地坐标以开通高血压通知。同时以 SKILL.md 形式提供 AI Agent Skill，可放入 Claude Code/Codex/Cursor 等技能目录用自然语言操作。Windows 需安装微软商店「Apple 设备」驱动；手表场景需下载约 68 KB 身份文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- locate 引擎免 Root 改全局定位，支持 --jitter 漂移与 GPX 轨迹回放
- GCJ-02/BD-09→WGS-84 纠偏，自动识别高德/百度坐标顺序
- send 引擎走 iAP2 + MFi-v3 硬件 GPS 通道，免开发者模式
- 内置 SKILL.md，可被 Claude Code/Codex/Cursor 等以自然语言调用

## 适用场景

- 临时修改微信、苹果地图、高德等 App 的定位并用完一键还原
- 回放 GPX 路线轨迹模拟移动定位
- 给国行 Apple Watch 临时切换地区开通高血压通知
- 通过 AI 助手用对话方式执行上述操作

## 场景标签

 · 领域:iOS 设备工具

## 证据(README 行号)

> L11: `apple-watch-health`（简称 `awh`）是一个**完全开源、永久免费、纯本地 USB 运行**的跨平台工具（同时内置 AI Agent Skill）：
> L22: |**AI 助手联动**|只能全程手动排查|原生 **AI Agent Skill**，装进 Claude Code / Codex / Cursor / Antigravity 说人话自动干活|
> L98: ### 2.4 懒人玩法：装给 AI 助手全自动操作（可选）

## 星数曲线

```mermaid
xychart-beta
    title "1837620622/apple-watch-health 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 14
    line [3, 4, 5, 6, 7, 8, 9, 11, 13, 13]
```

2026-11-30 3 → 2026-12-25 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `67269b2f57f4` · [字段定义](../../DATASET.md)*
