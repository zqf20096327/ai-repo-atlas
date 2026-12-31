# sqwishai/ippon

⭐ 165 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sqwishai/ippon) · [官网](https://sqwish.ai/blog/ippon) · 组织维护

**Mac 本地决策模型推理运行时：低延迟判定文本/音频/图像**

面向 Apple silicon Mac 的本地决策模型运行时，对文本、图像、音频、视频输出判定结果（yes/no 概率、选项概率、评分），提供 CLI（ippon decide）、Python 库（ippon.Decider）与 HTTP 服务（ippon serve）三种使用方式，兼容多组决策 API 端点。通过答案缓存与批量提问为 agent 工作流服务；安装器列出各模型精度与内存适配情况，运行前展示模型许可。要求 macOS 15+ 与 Apple silicon，Python 3.11+，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一模型服务多 agent 共享：ippon serve 后台服务与 ippon status 实时监控
- 提供 MCP server，可接入 Claude Code、Codex、Cursor 等编码 agent
- 多模态输入：图像、音频、视频、PDF 按模型原生方式读取
- 本地运行，数据不出 Mac；支持 :q8 8-bit 降内存运行

## 适用场景

- 让编码 agent 在会话中调用本地模型做批量判定任务
- 客服/工单文本分类、意图识别等低延迟判定
- 对图片、音视频、PDF 做本地化内容判定
- 通过 HTTP 服务替代云端决策 API，保持既有代码不改

## 场景标签

`多模态` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L136: To share one model with every app and agent on your Mac, serve it. In a terminal, `ippon serve kettei-core` prints
> L216: In your own Python process, `ippon.Decider` runs any model directly via `.decide()`, `.systemone()`, or `.sqwish()
> L173: To keep it in every session, add ippon's MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "sqwishai/ippon 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 54 --> 175
    line [64, 68, 71, 73, 119, 140, 148, 150, 152, 154, 158, 159, 161, 160, 162, 163, 165, 165]
```

2026-12-02 64 → 2026-12-31 165（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0c4aad96b643` · [字段定义](../../DATASET.md)*
