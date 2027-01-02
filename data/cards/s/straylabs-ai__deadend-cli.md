# straylabs-ai/deadend-cli

⭐ 352 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/straylabs-ai/deadend-cli) · 组织维护

**自托管的自主 Web 渗透测试 Agent CLI**

Deadend CLI 是一个自主式 Web 应用渗透测试工具：采用 ADaPT 架构（supervisor-subagent 层级），分侦察与利用两阶段执行，当标准工具失败时生成自定义 Python payload 并根据响应反馈迭代。模型接入通过 LiteLLM 抽象，配置写入 ~/.deadend/config.json，支持文本生成与嵌入两类模型。全本地执行，工具链基于 Playwright、Docker、WebAssembly 沙箱。README 声明在 XBOW 104 题验证集（黑盒）上使用 Kimi K2.5 达到约 80%。需 Docker，提供 Linux x86_64 / macOS ARM64 安装脚本与源码构建路径，`--codebase` 功能尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 反馈驱动迭代：工具失败时自动生成并调优自定义 Python payload
- ADaPT supervisor-subagent 架构与置信度决策（0-1.0 分级）
- 通过 LiteLLM 支持任意可部署 LLM，含本地 Ollama 与嵌入模型配置
- 完全本地执行，沙箱化工具（Playwright/Docker/WebAssembly）

## 适用场景

- 对授权目标做黑盒 Web 漏洞测试（SQL 注入、XSS、SSRF、IDOR 等）
- 用本地模型自托管运行渗透测试 Agent，数据不出内网
- 安全团队对比不同 LLM 在渗透任务上的表现

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L35: Deadend CLI is an autonomous web application penetration testing agent that uses feedback-driven iteration to adapt
> L41: - ADaPT-based architecture with supervisor-subagent hierarchy
> L262: Deadend CLI uses LiteLLM for model abstraction, which provides a unified interface to multiple LLM providers. Mode

## 星数曲线

```mermaid
xychart-beta
    title "straylabs-ai/deadend-cli 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 337 --> 351
    line [338, 339, 340, 341, 343, 344, 345, 346, 347, 346, 345, 346, 348, 349, 348, 350, 350]
```

2026-12-04 338 → 2027-01-02 350（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `0561854a5169` · [字段定义](../../DATASET.md)*
