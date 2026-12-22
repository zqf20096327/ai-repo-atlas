# BasaltIsBetter/dot

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/BasaltIsBetter/dot) · 个人维护

**为 Claude 编程代理提供的单色终端界面客户端**

一个用 Rust 编写的终端/桌面客户端，为 Claude 编程代理提供阅读式界面：提示词与回复按页面流式呈现，实时显示 token、速度、耗时、上下文与成本等指标。支持多会话并排（各自独立的目录、模型与颜色）、后台代理分道运行及容器内代理调用、右键快捷轮盘与技能页面。通过 Claude 订阅、Anthropic 账户或 API key 登录，沿用既有插件、MCP 服务器与设置；对克隆仓库的 hooks 与 MCP 配置执行前需用户确认。单个 Rust 二进制，使用 wgpu 绘制，仅支持 macOS 与 Linux。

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

## 能力要点

- 单 Rust 二进制、无 Electron，基于 wgpu 的 GPU 绘制界面
- 实时显示 token、tok/s、耗时、上下文与成本指标
- 多会话并排管理，各会话独立目录、模型与 effort 设置
- 克隆项目的 hooks/MCP/设置在运行前完整展示待确认

## 适用场景

- 在终端里以多会话方式并行运行 Claude 编程任务
- 用 API key 或 Claude 订阅接入编程代理工作流
- 在不受信任的第三方仓库中审查代理将要执行的 hooks 与 MCP 配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: **a black page for claude to write code on.**
> L24: - **your claude, your setup** — runs on your claude plan through claude code, on an anthropic account, or on an api

## 星数曲线

```mermaid
xychart-beta
    title "BasaltIsBetter/dot 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-22"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-06 4 → 2026-12-22 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `243ab2cf6bf3` · [字段定义](../../DATASET.md)*
