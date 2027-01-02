# spaceman2408/CharacterVault

⭐ 31 · TypeScript · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/spaceman2408/CharacterVault) · [官网](https://charactervault.app/) · 个人维护

**浏览器端 SillyTavern 兼容的角色卡编辑器，可选 AI 辅助写作与聊天**

在浏览器中运行的角色扮演角色卡编辑器：覆盖 V2/V3 字段编辑、lorebook 编辑与递归映射、PNG/JSON 导入导出、快照与 ZIP 备份，数据存于浏览器 IndexedDB。内置与角色对话功能（swipes、分支、摘要、prompt 检视器）。AI 功能全部可选且自带密钥：Orion 写作助手、Vega 自动编写卡片的 agent、AI 工具栏与卡片生成工作室；通过任意 OpenAI 兼容端点接入，无自有 AI 服务器。GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- V2/V3 角色卡与 SillyTavern lorebook 全字段编辑，含递归映射
- 数据仅存浏览器 IndexedDB，AI 功能可选且自带密钥
- Vega agent 编辑卡片时可预览 diff 再应用
- PNG 内嵌数据卡片与 SillyTavern Companion 双向同步

## 适用场景

- 为 SillyTavern 或兼容前端编写和管理角色卡
- 在浏览器中直接与角色对话并管理长对话
- 从概念或标签批量生成完整角色卡
- 多角色共享同一本 lorebook 并统一编辑

## 场景标签

`AI 写作` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L77: Every AI feature is optional. The editor, lorebooks, import, export, and snapshots all work without it. Chatting wi
> L79: To turn AI on, add any OpenAI-compatible endpoint in **Settings → AI**. Presets are included for NanoGPT (with sign

## 星数曲线

```mermaid
xychart-beta
    title "spaceman2408/CharacterVault 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2027-01-02"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-12-04 29 → 2027-01-02 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8eb7f689c424` · [字段定义](../../DATASET.md)*
