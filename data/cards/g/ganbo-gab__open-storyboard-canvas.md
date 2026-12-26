# ganbo-gab/open-storyboard-canvas

⭐ 423 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/ganbo-gab/open-storyboard-canvas) · [官网](https://ganbo-gab.github.io/open-storyboard-canvas/) · 个人维护 · 中文 README

**本地优先的桌面 AI 分镜节点画布，面向短片/漫画创作者**

基于 Tauri 2 + React 19 + Rust 的本地桌面应用，将多模型渠道、生成工作台、无限节点画布、3D 导演台与多作用域 Agent 整合为同一分镜工作流。用户接入自己的 API 渠道后发起图片/视频/音频/文本生成，结果可回流画布编排；3D 场景支持走位、四视图拍摄并送回画布；Agent 提供请求确认/辅助执行/完全执行三种模式，不开放任意系统文件与命令。项目与素材默认保存在本机，凭据托管于系统钥匙串/凭据管理器。提供 Windows/macOS 安装包，开发需 Node.js、Rust 与 Tauri 系统依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无限节点画布：文本/图片/视频/音频/分镜等节点连线编排，非破坏性资产编辑
- 3D 导演台与预演台：走位、机位、四视图拍摄并回流画布保留来源连线
- 多渠道管理：协议模板/接口文档自动生成配置接入，内置 ComfyUI 与 Dreamina CLI 入口
- 多作用域 Agent 支持审批模式与知识库挂载本地 Markdown 目录（兼容 Obsidian）

## 适用场景

- AI 短片与漫画创作中快速试用多个模型并编排分镜工作流
- 用 3D 场景预演人物走位与镜头后拍摄四视图作为画布素材
- 在本地管理多个中转站渠道、API Key 与模型能力
- 挂载本地 Markdown 笔记目录供 Agent 检索引用

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Local-first AI Storyboard & Infinite Canvas Desktop App**
> L6: 把多模型渠道、参考素材、无限节点画布、三维导演台与多作用域 Agent 连接起来的本地桌面 AI 分镜创作工具。
> L18: **Open Storyboard Canvas** 是一款本地优先（Local-first）的桌面 AI 分镜（AI Storyboarding）工作台，将多模型渠道、无限节点画布（Infinite Canvas）、三维导演台与
> L20: 面向 AI 短片与漫画创作者，覆盖“快速试模型 → 节点化编排 → 三维走位取景 → 素材复用”，项目与素材默认保存在本机。

## 星数曲线

```mermaid
xychart-beta
    title "ganbo-gab/open-storyboard-canvas 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 406 --> 424
    line [407, 408, 410, 411, 412, 413, 414, 415, 416, 417, 419, 420, 421, 423, 423]
```

2026-11-27 407 → 2026-12-26 423（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3d1cdf75177f` · [字段定义](../../DATASET.md)*
