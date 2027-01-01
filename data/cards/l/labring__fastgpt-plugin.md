# labring/fastgpt-plugin

⭐ 51 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/labring/fastgpt-plugin) · 组织维护 · 中文 README

**FastGPT 的插件系统：为平台提供工具与应用模板扩展**

将原属 FastGPT 的系统工具迁移并独立成插件仓库，通过模块化实现扩展：现有系统工具、应用模板与官方维护的模型预设，规划中的方向包括 RAG 算法、Agent 策略与第三方集成。插件机制支持独立执行、热插拔、版本管理、SSE 流式响应、本地调试与反向调用 FastGPT 宿主能力，并提供 CLI 脚手架生成示例插件，配套文档覆盖网关、运行时与 SDK 设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 脚手架一键生成插件工程（npx @fastgpt-plugin/cli）
- 热插拔与版本管理，SSE 流式响应
- 反向调用 FastGPT 宿主能力，URL 安装含 SSRF 防护
- 文档覆盖连接网关、本地池运行时与 OpenTelemetry 指标

## 适用场景

- 为 FastGPT 平台开发和上传自定义工具插件
- 本地调试插件后打包分发
- 获取官方维护的模型预设与应用模板

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: The system tools previously utilized in FastGPT have been migrated to this repository, and future development of ne
> L12: Deeply **modularize** FastGPT to achieve maximum **extensibility**.
> L26: - [x] Hot-swappable plugins

## 星数曲线

```mermaid
xychart-beta
    title "labring/fastgpt-plugin 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-12-02 50 → 2027-01-01 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ad03beeadb9e` · [字段定义](../../DATASET.md)*
