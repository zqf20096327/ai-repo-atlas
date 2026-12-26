# tongtou-matrix/tongtou-matrix

⭐ 3 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/tongtou-matrix/tongtou-matrix) · [官网](https://tongtoumatrix.com) · 组织维护 · 中文 README

**本地三栏多模型 AI 编码工作台，支持跨厂商盲审与证据封存**

纯 Go 单可执行文件实现的本地三栏工作台（CLI 与 loopback Web UI），零遥测。用户从不同厂商邀请模型独立交叉检查计划与结论，经批准后由持有写权限的本地 CLI 在现有项目中增量修改源码；无文件写权限的 chat-only 席位参与规划与评审。支持 OpenAI/Anthropic 兼容自定义网关、本地 Ollama、跨厂商热切换、授权测试记录 Git HEAD 与 diff SHA-256，并生成 Ed25519 签名证据包。Windows 为 Preview，完整工作台在 macOS/Linux（含 WSL2）提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三栏工作台：主模型加两个评审席位，最多三轮修订复审与投票
- 跨厂商盲审与 Ed25519 / SHA-256 签名证据包
- 支持 9 家云厂商与本地 Ollama，兼容 OpenAI/Anthropic 端点
- Brief Bridge 对 8 个官方网页模型做脱敏粘贴与只读盲审

## 适用场景

- 让不同厂商的模型独立交叉审查编码计划与关键结论
- 在本地项目中由 CLI 席位执行经批准的增量代码修改
- 用本地构建测试结果核验每处改动并归档签名证据

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: Tongtou Matrix is a local three-pane multi-model AI coding workbench whose CLI and web UI ship in one pure-Go execut
> L87: - **Cross-provider review.** Request formal review for independent findings, cross-examination, and a vote to cross
> L112: *Built-in support for **nine cloud providers and local Ollama** (strict read-only review seats require CLIs with v

## 星数曲线

```mermaid
xychart-beta
    title "tongtou-matrix/tongtou-matrix 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `87a143b95dbb` · [字段定义](../../DATASET.md)*
