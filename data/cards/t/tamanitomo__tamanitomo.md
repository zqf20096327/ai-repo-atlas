# tamanitomo/tamanitomo

⭐ 47 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/tamanitomo/tamanitomo) · 个人维护

**自托管 AI 陪伴应用：本地运行、持久记忆、自主日程**

自托管的 AI 陪伴应用（前身为 companion-kit），运行于用户自己的硬件（Linux、Android Termux、Windows、macOS），数据存储在本地 vault。基于 Hermes Agent 构建，支持持续记忆（append-only 事实账本引用原文）、晨晚例行程序、夜间自动写日记、关系阶段计量、多角色并行、通过 ComfyUI 或云图像模型生成图片，以及 Telegram/网页多渠道接力对话。消息发送由代码强制的静默时段与频率配额门控，vault 文件每 15 分钟自动 Git 提交。许可证为 PolyForm Noncommercial 1.0.0，仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码强制消息边界：静默时段与每日频率配额由独立守护进程检查
- 证据型记忆：关于用户的事实需引用原文，append-only 账本
- 接入本地 Ollama/LM Studio/vLLM 端点可 100% 离线运行，支持自动故障转移链
- Android Termux 一键脚本可将闲置手机变为 <3W 的 24/7 服务器

## 适用场景

- 在自己电脑或家用服务器上运行一个有持久记忆的 AI 陪伴
- 把旧手机改造成低功耗常驻陪伴服务器
- 通过 Telegram 和网页端接力同一段对话
- 用 ComfyUI 生成分享图片并经隐私审查门控

## 场景标签

`AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L5:  Soul of a Friend — A sovereign, self-hosted AI companion that has a life when you close the window.
> L22: Your companion lives in a folder on your own computer, phone, or home server. It is backed by whatever model you ch

## 星数曲线

```mermaid
xychart-beta
    title "tamanitomo/tamanitomo 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-11-22 44 → 2026-12-21 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e7f1ad75137b` · [字段定义](../../DATASET.md)*
