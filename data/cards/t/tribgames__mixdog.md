# tribgames/mixdog

⭐ 412 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/tribgames/mixdog) · [官网](https://mixdog.ai/) · 组织维护

**多模型编码 agent 编排桌面应用：主力模型规划、廉价模型执行**

基于 Electron 的开源桌面应用，编排多模型编码 agent：用户提交一个提示后，由主力模型负责规划，较便宜的模型并行执行搜索、编辑与验证，并内置编辑器、终端、Git、浏览器与桌面控制。内置 Rust harness，无需外部 CLI 与配置文件；支持按角色配置模型与回退、常驻机器人与 cron/webhook 例程、SSH 直连与扫码手机接管会话。提供 Windows/macOS/Linux 安装包与 npm CLI；本地模型运行仅限 Windows x64 + NVIDIA GPU。基准数据在 benchmarks/ 目录公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型编排：主力规划 + 并行子 agent 搜索/编辑/验证
- 内置 Rust harness，按角色设置模型与回退
- 常驻机器人、Goals、cron 调度与 webhook
- Terminal-Bench 2.1 基准记录与脚本公开

## 适用场景

- 用一个提示让多模型团队并行完成代码修改
- 配置常驻机器人定时/事件驱动处理仓库任务
- 通过 SSH 远程管理服务器上的编码会话
- 手机扫码接管桌面上的 agent 会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9:  The all-in-one desktop app to orchestrate multi-model coding agents.
> L34: Give one prompt. A strong lead plans while faster workers search, edit, and verify in parallel — alongside a built-
> L42: No external CLIs or config files. Sign in with Claude, ChatGPT, Grok, or Muse Code (or connect Gemini, API keys, or

## 星数曲线

```mermaid
xychart-beta
    title "tribgames/mixdog 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 250 --> 426
    line [264, 268, 270, 276, 279, 287, 291, 302, 314, 318, 320, 324, 328, 332, 333, 334, 335, 358, 366, 369, 371, 376, 380, 392, 401, 412]
```

2026-11-27 264 → 2026-12-26 412（+148）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `081c953be222` · [字段定义](../../DATASET.md)*
