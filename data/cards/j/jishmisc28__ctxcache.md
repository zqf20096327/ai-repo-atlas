# jishmisc28/ctxcache

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/jishmisc28/ctxcache) · [官网](https://jishmisc28.github.io/ctxcache/) · 个人维护

**诊断 AI agent 的 prompt 缓存为何失效的 CLI 测试工具**

ctxcache 在本地拦截 agent 的模型调用，比较各次请求的 prompt 前缀，检测缓存是否命中；若失效则定位破坏缓存的 prompt 位置（如开头的时间戳、乱序工具、被编辑的旧消息），估算可避免的成本并给出修改建议，且可在副本上验证修复。无需 API key、不改代码，通过 `ctxcache test --` 前缀命令运行，支持 Claude/OpenAI/Gemini/Bedrock 四类 API 与 Python/TypeScript SDK，还能以非零退出码接入 GitHub Actions 做每次变更检查。成本数字按供应商公开规则估算，OpenAI/Gemini 路径未经真实调用校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地拦截模型调用，无需 API key、无需改代码即可测试缓存命中
- 定位破坏缓存的具体 prompt 位置并估算可避免的成本（waste）
- 提供 observe/safe/optimize 三种请求处理模式与客户端包装方式
- 非零退出码支持在 GitHub Actions 中作为每次变更检查

## 适用场景

- 排查 agent 每次调用都重复支付整个长 prompt 的原因
- 在 CI 中防止改动引入缓存失效
- 调整系统提示结构（把时间戳移到消息末尾）前后对比验证

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L8: ctxcache checks whether your AI agent's prompt cache is working. If it is not, it shows which part of the prompt bre
> L20: Your agent runs as usual. ctxcache answers its model calls on your machine, compares the prompts, and prints a repo
> L158: |**Providers**|Anthropic Messages, OpenAI Chat and Responses, Gemini, Bedrock Converse|

## 星数曲线

```mermaid
xychart-beta
    title "jishmisc28/ctxcache 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a7e5e7cbcbab` · [字段定义](../../DATASET.md)*
