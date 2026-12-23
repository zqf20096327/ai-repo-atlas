# lessweb/deepcode-cli

⭐ 2,188 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lessweb/deepcode-cli) · [官网](https://deepcode.vegamo.cn) · 组织维护 · 中文 README

**为 DeepSeek 模型调优的终端 AI 编码助手 CLI**

以 npm 全局包形式分发的终端编码助手，通过 settings.json 配置模型与权限。功能包括 Agent Skills（项目/用户/内置三级扫描，兼容 .agents 跨客户端路径）、思考模式与推理强度控制、MCP 外部服务集成、图片理解、联网搜索、/plan 规划模式与细粒度权限确认。专门针对 DeepSeek 模型做工具与上下文调优，利用上下文缓存降低成本；同时兼容任意 OpenAI 接口。另有 VSCode 插件共享配置，DeepCode Plus 订阅为可选增值服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专为 DeepSeek 模型调优，原生支持思考模式与推理强度控制
- Agent Skills 三级扫描，兼容 .agents/skills 跨客户端互操作路径
- 支持 MCP 集成（GitHub、浏览器、数据库等）与自定义联网搜索脚本
- 细粒度权限控制：Shell/文件/网络操作可配置允许、询问或拒绝

## 适用场景

- 在终端用 DeepSeek 模型完成编码与规划任务
- 通过 Skills 和 MCP 扩展助手的工具能力
- 用 Coding Plan 或 OpenAI 兼容接口接入自有模型

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Deep Code 是专为 `deepseek-v4` 模型优化的终端 AI 编码助手，支持深度思考、推理强度控制、Agent Skills 以及 MCP 集成。
> L54: ### **为 DeepSeek 优化**
> L94: - `deepseek-flash`（即 V4.1 Flash，推荐使用）

## 星数曲线

```mermaid
xychart-beta
    title "lessweb/deepcode-cli 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 2182 --> 2191
    line [2186, 2188, 2190, 2187, 2188, 2187, 2188, 2185, 2183, 2185, 2186, 2188, 2187, 2188, 2190, 2189, 2188, 2188]
```

2026-11-24 2,186 → 2026-12-23 2,188（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a80bf2e531c6` · [字段定义](../../DATASET.md)*
