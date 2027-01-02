# riesbri/dshline

⭐ 26 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/riesbri/dshline) · [官网](https://dshline.xyz) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供终端原生 TUI 前端的开发者工具**

dshline 是 DeepSeek Harness 的终端原生前端，以进程内方式直接消费 Harness 能力，不创建并行 agent 运行时或状态层。其机制：Harness 插件发布标准能力，dshline 通过能力契约呈现为原生终端 UI；已完成的输出提交到真实终端 scrollback，仅有限活动区重绘，滚动、选择、复制保持可用。通过 npm 全局安装，首次运行需要 PATH 中有 pnpm；一次只支持一个 Harness 版本世代。沙箱与工具权限由 Harness 配置决定。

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

- 进程内消费 Harness 能力契约，不建独立运行时/状态层
- 已完成输出写入真实终端 scrollback，仅有限活动区重绘
- 通过标准 ctx 能力接口集成，Codex provider 已经由通用接口通过验收
- 支持 /work、/subagents、/sessions、/connect 等 15+ 终端命令

## 适用场景

- 在终端里操作 DeepSeek Harness 的会话与子代理
- 同时跟踪多个子代理的执行并查看输出
- 通过 /connect 经 Harness 统一配置模型与凭据

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5: **A terminal-native frontend for DeepSeek Harness.**
> L9: dshline runs in-process as a direct consumer of Harness capabilities rather than creating a parallel agent runtime o
> L42: `Harness plugin → standard capability → dshline presentation adapter → native terminal UI`

## 星数曲线

```mermaid
xychart-beta
    title "riesbri/dshline 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-24", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [27, 26, 26]
```

2026-12-03 27 → 2027-01-02 26（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ca2919778830` · [字段定义](../../DATASET.md)*
