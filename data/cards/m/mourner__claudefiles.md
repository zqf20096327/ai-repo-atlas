# mourner/claudefiles

⭐ 16 · JavaScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/mourner/claudefiles) · 个人维护

**为 Claude Code 用户提供配额/成本状态栏、危险调用拦截与性能笔记**

一组 Claude Code 效率工具：statusline 通过 settings.json 代码片段安装，显示订阅配额消耗速度、当轮/会话成本（按 API 定价从 transcript 计算）、prompt 缓存剩余时间与上下文占用，按阈值着色并显示 pace 投影；guard 以 PreToolUse hook 拦截会浪费上下文的调用（如未管道过滤的大文件 cat、GitHub 网页抓取），无法解析或出错时放行；js-perf-notes 是可按需引用的 JavaScript/V8 性能优化笔记 skill。guard 与 skill 以插件形式分发，需 bash 与 jq。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- statusline 显示 5 小时/周配额使用、pace 投影、成本与 prompt 缓存过期倒计时
- guard hook 拦截明确的浪费性工具调用并给出替代建议，无法解析时放行
- js-perf-notes 提供 V8 profiling、去噪基准测试等参考笔记
- 以 Claude Code 插件或手动 hook/symlink 两种方式安装

## 适用场景

- 监控 Claude Code 订阅配额的消耗进度与成本
- 阻止 AI 读取超大文件或抓取 GitHub 网页浪费上下文
- 让 Claude 在做 JS 性能优化时自动参考 V8 笔记

## 场景标签

 · 领域:开发者工具/LLM 使用效率

## 证据(README 行号)

> L3: Small Claude Code efficiency tools:
> L9: The guard and skill ship as the `claudefiles` plugin. The status line installs with a settings

## 星数曲线

```mermaid
xychart-beta
    title "mourner/claudefiles 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fc28750bf7ab` · [字段定义](../../DATASET.md)*
