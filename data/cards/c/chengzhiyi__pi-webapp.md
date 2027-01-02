# chengzhiyi/pi-webapp

⭐ 16 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/chengzhiyi/pi-webapp) · [官网](https://pi.emath.top/) · 个人维护 · 中文 README

**本地优先的个人 Agent 工作台：插件化画布上与 AI 协作创作**

基于 Pi 构建的开源、本地优先个人 Agent 工作台，通过可选交互插件扩展：3D Stage（Three.js 场景编排与动画导出）、OpenPencil（UI 设计画布）、OpenFilm Studio（多轨视频时间线）、Excalidraw（架构图）、Sheets（Univer 公式表格）、Docs（Markdown 协作）以及文件/终端/Git。核心机制是人工优先：手动编辑自动锁定，Agent 变更以可审查的提案/diff 形式合并，不静默覆盖。支持 BYOK 自带模型密钥，Web 端可 npx 一键运行，桌面端提供未签名的测试构建安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互插件同时提供 Agent 动作与完整可视化工作区（3D/设计/视频/图表/表格/文档）
- 人工编辑优先：Agent 变更走提案评审、diff 确认与冲突弹窗，不静默覆盖
- 本地优先：MIT 许可，BYOK 模型密钥，文件保存在本地工作区
- 3D Stage 支持拖入 .glb/.gltf/.obj/.stl 与 98 轨关键帧动画导出 PNG/MP4

## 适用场景

- 与 Agent 在真实画布上协作完成 3D 场景、UI 设计与视频剪辑
- 让 Agent 基于本地仓库生成并迭代架构图
- 本地管理财务/运营表格模型并保留手改单元格

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: An open-source, local-first personal Agent workbench built on Pi. Add interactive plugins for the way you create—fro
> L26: - **Local-first, yours to own.** MIT licensed, running locally in your browser or desktop app, with bring-your-own-
> L30: Most Agent extensions only add headless tools behind a chat box. In **pi-webapp**, optional plugins bring **both Ag

## 星数曲线

```mermaid
xychart-beta
    title "chengzhiyi/pi-webapp 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 17
    line [5, 10, 12, 13, 14, 13, 14, 15, 16, 16]
```

2026-11-10 5 → 2027-01-02 16（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `34b888b3eb4a` · [字段定义](../../DATASET.md)*
