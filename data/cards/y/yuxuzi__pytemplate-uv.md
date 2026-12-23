# yuxuzi/pytemplate-uv

⭐ 30 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yuxuzi/pytemplate-uv) · 个人维护

**用 uv 生成标准化 Python 项目骨架的确定性脚手架 CLI**

一个 Python 项目模板生成工具：选择 profile（Typer CLI 包、库或 FastAPI 服务）与组件（数据库、认证、后台任务、容器、MCP 等），生成通过 lint、格式化、类型检查与测试的 uv 原生项目。关键机制包括字节级确定性输出、写入前 validate/plan 校验、组件 requires/conflicts 依赖解析、拒绝模板执行任意代码，以及按 tag/commit/digest 锁定的模板包索引 pytemplate-hub。同时为 Claude Code、Codex、Copilot 等编码 agent 安装技能。需要 Python 3.11–3.15。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性生成：相同请求产出字节相同的项目，CI 覆盖每个组件组合
- 组件依赖解析与 validate/plan 预览，写入前校验请求
- 模板包索引 pytemplate-hub 按 tag/commit/digest 锁定
- 为 Claude Code 等编码 agent 安装 pytemplate/pytemplate-find/pytemplate-author 技能

## 适用场景

- 快速创建带测试、lint、类型检查与 CI 的 Python CLI 包或 FastAPI 服务
- 把已有 cookiecutter 模板转换为模板包
- 在 CI 或离线环境复现生成项目

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: pytemplate-uv is a deterministic application factory that generates **uv-native** Python
> L74: - **For coding agents:** every project carries an `AGENTS.md` with review guidelines for its

## 星数曲线

```mermaid
xychart-beta
    title "yuxuzi/pytemplate-uv 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-14", "2026-12-23"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-24 28 → 2026-12-23 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e779002e063e` · [字段定义](../../DATASET.md)*
