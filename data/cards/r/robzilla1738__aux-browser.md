# robzilla1738/aux-browser

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/robzilla1738/aux-browser) · [官网](https://withaux.com) · 个人维护

**面向 Apple silicon Mac 的 Chromium 浏览器，内置侧栏 AI agent**

Aux 是一个面向 Apple silicon Mac 的 Chromium 浏览器，提供标签页、书签与 pin 的 Spaces 分组、侧栏 agent 交互，以及 iPhone/iPad 的会话接续。仓库包含浏览器扩展、本地 daemon、Mac helper、iOS 应用和便携 CLI，支持一条命令构建完整未签名 Mac 应用或单独构建各组件。接入 AI provider 需用户自带 API key 或使用已有 CLI；账户与同步为可选功能。系统要求 macOS 15 及以上、Apple silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标签页、pin 与书签组织为 Spaces
- 侧栏 agent 与 Computer Use helper（含独立 SDK）
- 搜索、记忆与启动器建议，记忆模型可独立验证
- 支持从配对 Mac 经 Linux 终端使用便携 CLI

## 适用场景

- 在 Mac 浏览器中分组管理标签与书签
- 在浏览器侧栏与 agent 协作完成网页任务
- 在 iPhone/iPad 上接续 Mac 上的浏览会话
- 为其他应用嵌入 Computer Use 能力

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  One place for all the work you do: a fast Chromium browser for Apple silicon Macs, with the AI tools you already us
> L15: Aux is a Chromium browser for Apple silicon Macs. Group tabs, pins and bookmarks into Spaces, work with an agent in

## 星数曲线

```mermaid
xychart-beta
    title "robzilla1738/aux-browser 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 11
    line [8, 9, 10, 10]
```

2026-12-21 8 → 2027-01-01 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `72811eec0da8` · [字段定义](../../DATASET.md)*
