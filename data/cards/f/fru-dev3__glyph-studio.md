# fru-dev3/glyph-studio

⭐ 38 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/fru-dev3/glyph-studio) · [官网](https://glyph.fru.dev/bot) · 组织维护

**Mac 上的本地优先个人 agent 入口：对话带引用、保存需确认**

Glyph 家族中的 agentic harness，以原生 Mac 应用形式提供。用户与 agent 对话，每条回复展示其读取的内容（编号引用）及请求保存的项，需用户确认后才写入；vault 对应用只读，保存经由 Glyph Engine 并支持 Undo。可读取 Well、Time、Jot、CRM、Omega 等 Glyph 应用的数据源，支持 Markdown 渲染与明暗模式，内置演示 vault。安装可用 Glyph Native 或签名 dmg，需 macOS 26；也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 回复带编号引用，显示读取内容与请求保存项
- vault 对应用只读，保存经 Glyph Engine 且支持 Undo
- 本地运行，含演示 vault，无需上传数据
- 提供 Glyph Native 安装器与 Apple 签名公证的 dmg

## 适用场景

- 在 Mac 本地管理个人知识与日程（Well/Time/Jot/CRM/Omega）
- 要求保存动作可控可撤销的个人 agent 交互
- 试用演示 vault 评估本地 agent 工作流

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L9:  The agentic harness of the Glyph family, native on the Mac.
> L15: Chat with your agents. Each reply shows what it read (numbered, cited) and what it asks to save,
> L18: Replies render Markdown. Your vault is read-only to the app; agents save to it through Glyph Engine,

## 星数曲线

```mermaid
xychart-beta
    title "fru-dev3/glyph-studio 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-24"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-11-25 39 → 2026-12-24 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a8abc917f778` · [字段定义](../../DATASET.md)*
