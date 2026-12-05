# genalyu/office-cursor

⭐ 269 · Swift · MIT · 推送 2026-12-02 · [GitHub](https://github.com/genalyu/office-cursor) · 个人维护 · 中文 README

**macOS Word/PPT 编辑助手：AI 建议先预览再采纳**

面向 Microsoft Word 和 PowerPoint 的开源 macOS 编辑助手：在文稿左下角显示 AI 修改预览，按 Tab 采纳。Word 支持段落改写、插入、对齐、标题设置与自动搜图；PowerPoint 支持页面修改建议、几何调整与公有领域素材插入。支持 Codex CLI、OpenAI、阿里云百炼三种模型连接，密钥存 macOS 钥匙串。当前为预览版，未做 Apple 公证，Intel Mac 需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 修改建议先预览、按 Tab 采纳，采纳后自动继续预测
- 模型自行生成关键词搜索 Wikimedia Commons 公有领域/CC0 配图
- 支持 Codex CLI、OpenAI、阿里云百炼三种模型连接
- 输出原生可编辑对象，未采纳建议 15 秒自动更换

## 适用场景

- 在 Word/PPT 中按具体要求让 AI 改写文字或插入段落
- 为幻灯片自动搜索公有领域配图并预览后插入
- 保持对 AI 修改的逐步控制，逐条采纳或忽略

## 场景标签

`AI 助手` `AI 写作` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L11: **Office Cursor 是用于 Microsoft Word 和 PowerPoint 的开源 macOS 编辑助手。** 留在文稿中查看左下角预览，按 Tab 采纳；需要提出具体要求时再打开控制窗口。
> L90: 2. 在「模型连接…」选择 Codex CLI、OpenAI 或阿里云百炼。API 密钥保存在 macOS 钥匙串；Codex CLI 需先登录。

## 星数曲线

```mermaid
xychart-beta
    title "genalyu/office-cursor 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 43 --> 289
    line [63, 108, 161, 204, 269]
```

2026-11-30 63 → 2026-12-05 269（+206）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9e89ed00b1fb` · [字段定义](../../DATASET.md)*
