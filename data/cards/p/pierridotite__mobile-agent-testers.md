# pierridotite/mobile-agent-testers

⭐ 5,970 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pierridotite/mobile-agent-testers) · [官网](https://pierridotite.github.io/explore-compile-replay/) · 个人维护

**20 个 Claude Code agent 在 20 台模拟手机上并行探索测试移动 App**

以 GitHub Actions 模板仓库形式分发：每个 tester 是一个 Claude Code agent，各自驱动一台 Android 模拟器或 iOS Simulator，扮演不同 persona（语言、字号、设备形态）探索被测 App，产出带截图的 bug 报告；报告在 runner 上加密，无服务器端。运行 6 种用途（新用户探索、单功能端到端、复现 bug、改进报告、版本对比、手机浏览器测网站）。作者声明其非确定性，不能替代支付/登录等 E2E 测试；Android 路径可经 ECR 编译为无模型的 Maestro 回放（实验性）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 台手机并行、14 种语言 persona 探索，产出编号截图的 bug 报告
- Android 路径经 ECR 编译为 Maestro 流程，无模型回放
- 报告/截图/轨迹用用户公钥加密，公共日志只显示计数与状态
- 支持 Anthropic 兼容模型（OpenRouter、DeepSeek、Kimi 等）

## 适用场景

- 发布前按 persona 探索 App，找出无人想到测试的断路、翻译、布局问题
- 用指定 persona 复现用户 bug 报告
- 对比两个分支/构建版本的表现
- 把 agent 发现的 bug 固化为可回放的自动化检查

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **20 AI testers on 20 different phones, in parallel, on GitHub's free runners.**
> L25: **In short.** Each tester is a Claude Code agent with its own Android emulator or iOS Simulator on GitHub Actions. 
> L96: Any Anthropic-compatible model works, from Claude Haiku to OpenRouter, DeepSeek, Kimi, GLM, MiniMax or Qwen; findin

## 星数曲线

```mermaid
xychart-beta
    title "pierridotite/mobile-agent-testers 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3149 --> 6226
    line [3405, 3512, 3661, 3845, 4000, 4226, 4318, 4368, 4420, 4464, 4646, 4755, 4943, 5000, 5042, 5079, 5170, 5229, 5278, 5352, 5405, 5445, 5488, 5806, 5895, 5970, 5970]
```

2026-12-04 3,405 → 2027-01-02 5,970（+2,565）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `99b175cb0dd7` · [字段定义](../../DATASET.md)*
