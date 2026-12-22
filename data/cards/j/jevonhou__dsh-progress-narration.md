# jevonhou/dsh-progress-narration

⭐ 3 · JavaScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/jevonhou/dsh-progress-narration) · 个人维护 · 中文 README

**DSH 插件：让 agent 干活途中在对话里播报进度**

一个 DeepSeek Harness（DSH）插件，解决 agent 长时间只调用工具、正文零输出导致的进度不可见问题：按档位检测模型连续纯工具调用（克制/标准/话多分别 6/3/2 步），在下一次请求注入简短提醒，促使模型在任务途中输出阶段性说明。通过输入框气泡图标设置播报频率，默认仅对主代理启用。以 JavaScript 编写、直接在 Harness 中运行，无需构建；要求 DSH 0.2.2-rc.1 以上，README 注明仅在 macOS 验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按档位检测连续纯工具调用次数并在下次请求注入提醒
- 三档播报频率（克制/标准/话多）通过气泡面板设置
- 纯 JavaScript 插件，直接在 Harness 中运行，无需构建
- 支持从 GitHub 仓库地址或 npm 包名安装

## 适用场景

- DSH 跑长命令时想看到中间进展说明
- 调整 agent 播报的频繁程度
- 为 DSH 开发自己的插件时参考其注册与调试方式

## 场景标签

 · 领域:AI Agent 工具/开发工具

## 证据(README 行号)

> L5:  让 DSH 边干活，边在对话里报个进度。
> L38: 需要 DeepSeek Harness `0.2.2-rc.1` 或更新版本。已在 macOS 上验证，其他平台尚未实测。
> L50: 插件使用 JavaScript，直接在 Harness 中运行，无需单独构建。

## 星数曲线

```mermaid
xychart-beta
    title "jevonhou/dsh-progress-narration 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a2694ea0b273` · [字段定义](../../DATASET.md)*
