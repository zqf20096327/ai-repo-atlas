# DevLoops-ai/unified-brain

⭐ 43 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/DevLoops-ai/unified-brain) · [官网](https://www.devloops.ai) · 组织维护

**无循环编码 agent harness：单次证据收集替代 ReAct 循环**

面向编码任务的非自回归 agent harness：用 tree-sitter 解析加 SQLite/Semble 索引、由小型决策模型（Jev）两阶段过滤，一次性向 writer 模型提交扁平化证据载荷，最多三轮 writer 调用并在轮间执行测试/编译检查，替代逐轮累积上下文的 ReAct 循环。附 rogue-protector 守卫层，在 shell 命令执行前进行检查并检测 specification gaming；提供 Electron 式桌面应用与 mini-swe-agent 接口的 harness。从源码运行，需 OpenRouter key；测试发现功能为实验性，仅 macOS 验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次扁平证据步骤替代逐轮累积的 ReAct 循环，上下文持久化在 SQLite
- rogue-protector 守卫：shell 命令执行前检查与 specification gaming 检测（beta）
- 附 SWE-bench Pro V2、SWE-QA-Pro、YoloFS-Ext 基准脚本与结果文件
- 支持 OpenRouter、LiteLLM 兼容 provider 或 OpenAI 格式本地服务器

## 适用场景

- 在长任务编码 agent 中控制 token 成本与上下文丢失
- 为编码 agent 的 shell 命令执行添加安全守卫
- 复现或对比 SWE-bench Pro V2 基准结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: unified-brain is essentially an alternative to the ReAct loop.
> L72: |The harness (rogue-mini)|`rogue-mini/`|mini-swe-agent's interface in front of our frame. What you type goes one of
> L189: You need Python 3.11 or newer, Node.js, and an OpenRouter

## 星数曲线

```mermaid
xychart-beta
    title "DevLoops-ai/unified-brain 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 37 --> 44
    line [38, 39, 42, 43, 43]
```

2026-12-04 38 → 2027-01-02 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bc4691022ae6` · [字段定义](../../DATASET.md)*
