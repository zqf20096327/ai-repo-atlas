# voideditor/void

⭐ 28,693 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/voideditor/void) · [官网](https://voideditor.com) · 组织维护

**开源 AI 代码编辑器：在代码库上运行 AI agent**

基于 VS Code 仓库 fork 的桌面应用，用户可在代码库上使用 AI agent、对变更做 checkpoint 与可视化，并接入任意模型或本地托管模型；消息直接发送给模型提供商，产品声明不保留用户数据。仓库包含桌面应用完整源码，提供代码库指南与贡献指南，并说明其扩展 VS Code 构建流水线（React + Tailwind）、自建 AI provider 支持自动补全（FIM）、以及打包签名与自动更新的 GitHub Actions 流程。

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

- 在代码库上使用 AI agent，并对变更做 checkpoint 与可视化
- 可接入任意模型或本地托管模型，消息直达提供商且声明不保留用户数据
- 基于 VS Code 仓库 fork，自建 AI provider 支持 FIM 自动补全
- EditCodeService 支持以流式 diff 展示代码编辑

## 适用场景

- 在编辑器中让 AI agent 修改我的代码库
- 接入自己的模型或本地模型来辅助编码
- 基于其开源改动构建自己的 VS Code 变体

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L10: Use AI agents on your codebase, checkpoint and visualize changes, and bring any model or host locally. Void sends m
> L12: This repo contains the full sourcecode for Void's Desktop app. If you're new, welcome!
> L22: Void is a fork of the vscode repository. For a guide to our codebase, see VOID_CODEBASE_GUIDE.

## 星数曲线

```mermaid
xychart-beta
    title "voideditor/void 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28682 --> 28694
    line [28683, 28684, 28686, 28689, 28692, 28693]
```

2026-12-13 28,683 → 2026-12-19 28,693（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b5b96cf6e8f1` · [字段定义](../../DATASET.md)*
