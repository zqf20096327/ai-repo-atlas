# skovtun/coherent-design-method

⭐ 22 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/skovtun/coherent-design-method) · [官网](https://getcoherent.design) · 个人维护

**治理 AI 编码代理改前端：限定范围、浏览器验证、失败回滚**

面向使用 Claude Code/Codex 等编码代理开发 Next.js 应用的前端开发者，提供治理化编辑层：代理每次修改须声明作用范围与写入文件集，Coherent 基于 TypeScript AST 构建代码图谱并给出影响面，随后运行类型检查、生产构建、桌面/移动端截图、像素 diff、hydration 错误与身份泄漏检测，输出五种裁决，失败编辑默认回滚且只触及该次编辑的文件。经 npm CLI 安装，以 MCP 服务器形式接入代理，也可脱离代理由 CLI 调用。旧生成管线已标记弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 TS AST 的代码图谱与影响面分析（作用范围：tokens/component/variant/page/new-component）
- 真实浏览器验证：构建、截图、像素 diff、hydration 错误与身份泄漏检测
- 失败编辑回滚仅触及该次编辑自身文件，不影响并发手改
- MCP 服务器暴露四个治理工具，PreToolUse hook 拦截越界写入

## 适用场景

- 用 Claude Code 改 UI 时确保改动只影响目标页面
- 多页面共用组件的像素级回归验证
- 让代理自动修复被拒绝的编辑或回滚

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  An open-source platform that governs AI-built frontends: your coding agent designs and builds the UI;
> L16: Coherent is that layer. Since v0.27.0 it no longer generates design itself (ADR-0011: in a head-to-head on the same
> L58: |`.mcp.json`|`coherent mcp --profile agent`: four governance tools|

## 星数曲线

```mermaid
xychart-beta
    title "skovtun/coherent-design-method 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-22 22 → 2026-12-21 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b3160a569613` · [字段定义](../../DATASET.md)*
