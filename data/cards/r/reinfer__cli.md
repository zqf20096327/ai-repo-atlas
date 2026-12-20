# reinfer/cli

⭐ 23 · Rust · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/reinfer/cli) · [官网](https://reinfer.io) · 组织维护

**UiPath IXP 平台的 CLI 与 Rust 客户端库**

UiPath IXP（原 Re:infer，通信挖掘平台）的官方命令行工具，用于管理 sources、datasets 等资源，导入导出通信数据（含人工标注），并通过 context 机制在多用户 token 与多集群端点间切换。另在 api 目录提供可独立使用的 Rust 客户端库。安装途径包括三平台静态链接二进制（官方推荐）、Debian .deb 包，以及需 Rust 工具链的 cargo install / 手动源码构建（README 提示非贡献者不建议从源码构建）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- sources、datasets、comments 等资源的增删改查命令
- 多 context 状态化认证，支持多端点与 HTTP 代理配置
- 批量下载含人工标注的原始数据（备份/迁移/转换用途）
- zsh/bash shell 自动补全与着色终端输出

## 适用场景

- 从命令行管理 IXP 平台的数据集与数据源
- 备份或迁移通信数据及其人工标注
- 在多个账户/集群之间切换认证上下文

## 场景标签

 · 领域:开发者工具/API 客户端

## 证据(README 行号)

> L21: `re` is the official command line interface for UiPath IXP. It simplifies managing resources, such as sources and d
> L25: The api directory contains a Rust client library for IXP which can be used for API access independently. Please ref

## 星数曲线

```mermaid
xychart-beta
    title "reinfer/cli 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-21 23 → 2026-12-20 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `37539cbcb310` · [字段定义](../../DATASET.md)*
