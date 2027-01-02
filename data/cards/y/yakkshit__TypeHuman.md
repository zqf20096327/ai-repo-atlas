# yakkshit/TypeHuman

⭐ 4 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yakkshit/TypeHuman) · [官网](https://typehuman.cedzlabs.com/) · 组织维护

**面向开发者：编排人类意图、AI 生成与 OS 执行的确定性多语言语言**

构建于 TypeScript 之上的高层多语言编排语言（.th），单文件通过后端适配器编排 Rust、Python、Go 与 TypeScript。提供精确 decimal 数学、显式 int/float/tensor 原语、基于 allow{} 能力声明的 OS 安全沙箱，以及 th sign 将 Ed25519/SSH/Passkey 密钥绑定到 AST 哈希的人来源签名机制。支持编译到 TS/React/Next.js 目标，提供 CLI、macOS 安装包与 VS Code/Cursor 扩展。当前为 v0.6.7 早期 beta，1.0 前不保证向后兼容，密码学实现未经第三方审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 .th 文件经可插拔适配器编排 Rust/Python/Go/TypeScript
- th sign 将外部密钥绑定 AST 哈希，AI 无法伪造人类签名
- allow{} 显式声明文件/网络/进程能力访问
- th skill init 写入 <4KB 技能文件供 AI 编码 agent 遵循 .th 规则

## 适用场景

- 用统一语言编排多后端（Rust 性能/Python ML/TS DX）项目
- 对 AI 生成代码做人类来源签名与防篡改校验
- 在能力沙箱中限制敏感文件与网络访问
- 编译生成 React 组件或 Next.js API 路由

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **A deterministic, high-level polyglot orchestration language built on top of TypeScript — designed as a safe, predi
> L14: - **Polyglot without glue code:** One `.th` file orchestrates **Rust** (speed/OS), **Python** (ML via Apache Arrow)
> L83:  Install TypeHuman's compact `< 4 KB` skill file into any project so AI coding agents follow `.th` rules without co

## 星数曲线

```mermaid
xychart-beta
    title "yakkshit/TypeHuman 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `12cdcb92cce2` · [字段定义](../../DATASET.md)*
