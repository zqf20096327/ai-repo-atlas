# anthropics/claude-plugins-official

⭐ 49,386 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/anthropics/claude-plugins-official) · [官网](https://code.claude.com/docs/en/plugins) · 组织维护

**Anthropic 官方维护的 Claude Code 插件市场目录**

由 Anthropic 官方管理的 Claude Code 插件市场仓库，仅托管 Anthropic 自有插件；第三方插件提交已迁移至 claude.ai/directory/manage，marketplace.json 对第三方逐步收缩。插件经 Claude Code 的 /plugin install 命令安装，仓库定义了标准插件目录结构（plugin.json 元数据）、不可变命名与 renames 自动迁移机制，以及无 manifest 的 skill-bundle 插件声明方式。安装前需自行评估插件信任风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 0,42 位贡献者
- 涨星:近 1 天 **+1,794**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:— · 协议:MCP

## 能力要点

- 通过 Claude Code 插件系统直接安装：/plugin install {name}@claude-plugins-official
- 定义标准插件结构与 plugin.json 元数据规范
- 插件名不可变，支持 renames 映射自动迁移旧安装
- 支持无 manifest 的 skill-bundle 插件（strict: false 声明 skills 数组）

## 适用场景

- 在 Claude Code 中发现并安装 Anthropic 官方插件
- 为 Claude Code 开发插件时参考 example-plugin 参考实现
- 将仓库内的 SKILL.md 技能打包为插件分发

## 场景标签

 · 领域:开发者工具/AI 编码生态

## 证据(README 行号)

> L6: Anthropic's own plugins for Claude, and the `claude-plugins-official` marketplace for Claude Code.
> L23: Plugins can be installed directly from this marketplace via Claude Code's plugin system.

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/claude-plugins-official 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 46165 --> 49582
    line [46449, 46753, 46906, 47040, 47178, 47283, 47384, 47473, 47575, 47662, 47730, 47823, 47906, 47975, 48066, 48221, 48346, 48472, 48561, 48670, 48816, 48955, 49059, 49156, 49222, 49298, 49298]
```

2026-11-08 46,449 → 2026-12-08 49,298（+2,849）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `88737a6e5b5c` · [字段定义](../../DATASET.md)*
