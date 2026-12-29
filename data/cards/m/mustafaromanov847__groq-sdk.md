# mustafaromanov847/groq-sdk

⭐ 436 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/mustafaromanov847/groq-sdk) · [官网](https://mustafaromanov847.github.io/groq-sdk/) · 个人维护

**面向开发者的 Groq 低延迟推理客户端（Python/TypeScript）**

面向 Windows 10/11 环境的 Groq 推理客户端库说明页，覆盖 chat completions、流式响应与工具调用三类接口，提供 Python 与 TypeScript 客户端。内容以一位物流初创后端工程师的日常使用叙述展开：从环境变量读取 API key、客户端实例化、stream=True 切换、工具调用参数调试，到 pytest 录制响应复用与配置字典固定模型/温度参数。页面声明为独立撰写、非官方（L59），未含完整 API 文档正文，需跳转参考页查看。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 chat completions、流式响应与工具调用接口
- Python 与 TypeScript 两种客户端
- 从环境变量读取 API key 的客户端实例化示例
- pytest 录制响应以复跑提示词

## 适用场景

- 为工单分诊等内部助手接入 Groq 推理
- 调试流式输出中工具调用的增量参数
- 团队共享录制的提示词回归测试

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5:  Groq Sdk - low latency inference, streaming responses, tool calling, Python and TypeScript
> L59: Groq Sdk is a trademark of its respective owner. This page is an independent write-up and is not affiliated with or

## 星数曲线

```mermaid
xychart-beta
    title "mustafaromanov847/groq-sdk 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 6 --> 475
    line [45, 181, 264, 378, 436, 436]
```

2026-12-24 45 → 2026-12-29 436（+391）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a20036458629` · [字段定义](../../DATASET.md)*
