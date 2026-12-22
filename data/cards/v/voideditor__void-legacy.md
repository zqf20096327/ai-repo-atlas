# voideditor/void-legacy

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/voideditor/void-legacy) · 组织维护

**开源 AI 代码编辑器（VS Code fork）旧版源码备份**

Void 的 legacy 版本仓库，为新版仓库的备份。产品本身是基于 vscode 仓库 fork 的桌面应用，支持在代码库上使用 AI agent、对变更做 checkpoint 与可视化，可接入任意模型或本地托管模型，消息直接发送到 provider 而不保留用户数据。README 描述了其扩展 VS Code 的技术改动：React+Tailwind 构建管线、打包签名自动更新的 GitHub Actions、自建的 AI provider 代码（支持 FIM 自动补全）、以及用于流式 diff 编辑的 EditCodeService 等服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 vscode 仓库 fork 的桌面应用，源码完整公开
- 支持任意模型接入或本地托管，消息不保留用户数据
- 自建 AI provider 代码，支持 FIM 自动补全与 thinking/tool 标签语法
- EditCodeService 支持代码流式输入时的 diff 展示

## 适用场景

- 在代码库上运行 AI agent 并可视化变更
- 使用自有模型或本地模型进行代码补全与编辑
- 参考其对 VS Code 的扩展方式开发自己的版本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Use AI agents on your codebase, checkpoint and visualize changes, and bring any model or host locally. Void sends m
> L24: Void is a fork of the vscode repository. For a guide to our codebase, see VOID_CODEBASE_GUIDE.

## 星数曲线

```mermaid
xychart-beta
    title "voideditor/void-legacy 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `275073eefd6a` · [字段定义](../../DATASET.md)*
