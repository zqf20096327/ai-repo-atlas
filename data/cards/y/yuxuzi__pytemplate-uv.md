# yuxuzi/pytemplate-uv

⭐ 30 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yuxuzi/pytemplate-uv) · 个人维护

**生成 uv 原生 Python 项目模板的确定性脚手架 CLI**

基于 uv 包管理器的应用工厂式脚手架工具：选择 profile（Typer CLI 包、库或 FastAPI 服务）并组合组件（数据库、认证、后台任务、MCP 等），生成首提交即通过 lint、格式化、类型检查与测试的项目；同一请求产生字节级相同的输出，生成前用 validate/plan 校验且不写入文件。自带 hub 索引按 tag/commit/digest 校验模板包，可为 Claude Code 等 agent 安装三个技能。要求 Python 3.11–3.15，支持 Linux/macOS/Windows。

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

- 确定性生成：相同请求输出字节级相同的项目
- 生成前 validate/plan 校验请求，不写入任何文件
- 模板包机制：组件声明 requires/conflicts，生成器自动解析合并依赖
- 为 Claude Code 等 agent 提供 pytemplate/pytemplate-find/pytemplate-author 三个技能

## 适用场景

- 快速生成带测试、lint、类型检查与 CI 的 Python 项目骨架
- 将既有 cookiecutter 模板转换为可校验的模板包
- 团队内以模板包形式分发标准化项目结构

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: pytemplate-uv is a deterministic application factory that generates **uv-native** Python
> L74: - **For coding agents:** every project carries an `AGENTS.md`, and `uvx pytemplate-uv@latest skill

## 星数曲线

```mermaid
xychart-beta
    title "yuxuzi/pytemplate-uv 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-14", "2026-12-20"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-21 28 → 2026-12-20 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6b4b90b71b43` · [字段定义](../../DATASET.md)*
