# harnessprotocol/harness-kit

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/harnessprotocol/harness-kit) · [官网](https://harnesskit.ai) · 组织维护

**为开发者统一管理各 AI 编码工具配置的桌面应用与 CLI**

读取机器上各 AI 编码工具的 MCP 服务器、技能、指令文件与权限设置，在网格中显示差异与缺口，并以 harness.yaml 作为单一配置源，编译写回各工具的原生格式。提供复制缺失配置、漂移检查与 CI 集成（GitHub Action）、capture/apply/rollback 迁移、17 个 Claude Code 插件市场。分发形式包括 macOS/Linux 桌面应用与 CLI（npm、brew、安装脚本、发布包），CLI 需 Node.js 24+。Hooks 与 subagents 尚未编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个 AI 编码工具的配置读取与编译写回
- harness.yaml 单一配置源，支持 capture/apply/rollback
- 漂移检查 CLI（harness check）与 GitHub Action CI 集成
- 17 个 Claude Code 插件的应用内浏览与安装

## 适用场景

- 为多个 AI 编码工具统一维护 MCP 服务器与技能配置
- 团队通过项目内 harness.yaml 作为共享基线并防漂移
- 把已有工具配置迁移到另一工具或新机器
- 在 CI 中校验编译后的配置文件是否与配置源一致

## 场景标签

 · 领域:开发者工具/AI 编码工具配置管理

## 证据(README 行号)

> L5: **One setup for every AI coding tool.**
> L7: See the MCP servers, skills and instructions each tool on your machine has, copy what one is missing, and keep them 
> L24: **harness-kit reads them all, shows what differs, and writes one setup back to each tool in its own format.**

## 星数曲线

```mermaid
xychart-beta
    title "harnessprotocol/harness-kit 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-18", "2026-12-30"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-01 13 → 2026-12-30 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b1605181d49b` · [字段定义](../../DATASET.md)*
