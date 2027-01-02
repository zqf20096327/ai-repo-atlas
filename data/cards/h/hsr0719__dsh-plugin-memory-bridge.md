# hsr0719/dsh-plugin-memory-bridge

⭐ 4 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/hsr0719/dsh-plugin-memory-bridge) · [官网](https://hsr0719.github.io/dsh-plugin-memory-bridge/dashboard/) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供零 LLM 成本的上下文压缩与跨会话项目记忆插件**

基于 Cordis 架构的 DeepSeek Harness（dsh）插件，继承官方 dsh-compaction-basic 并可替换之：用毫秒级本地归约替代 LLM 摘要完成会话内上下文压缩，被压工具输出卸载至 Swap 并注册回捞工具；v0.4.0 起支持按 repo 隔离的跨会话项目记忆与不超过 1500 字的开工简报编译，v0.4.1 增加 TTL 过期、注入去重与 KV-Cache 冻结前缀。零 npm 运行时依赖、无需 Python；可选接入 Python memory_bridge 获得本地 ONNX bge-m3 向量检索。MIT 许可，提供 npm test/bench/demo 脚本。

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

- 压缩阶段 0 LLM Token，纯本地 6 类工程事件归约
- Swap 冷区卸载与 memory_bridge_swap_recall 精确回捞
- 跨会话项目记忆含 TTL 过期、superseded 标记与同会话注入去重
- 编译不超过 1500 字的开工简报，支持子代理冷启动

## 适用场景

- 为 dsh 长会话压缩上下文且不消耗 LLM Token
- 新会话或派发子代理时生成项目开工简报
- 跨会话沉淀工程约束、架构决策与踩坑记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **DeepSeek Harness (`dsh`) 零依赖、零 LLM 成本「会话内压缩 + 跨会话项目记忆 + 防失忆简报」三位一体插件**（基于 Cordis 架构）。直接继承官方 `@deepseek-ai/dsh-comp
> L20: |**压缩阶段 LLM 消耗**|每轮调 `ctx.llm.stream()`（4 轮实测消耗 **44,206 Tokens**）|**0 LLM Tokens**（纯本地 6 类工程事件归约，约 15ms）|

## 星数曲线

```mermaid
xychart-beta
    title "hsr0719/dsh-plugin-memory-bridge 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e1a3d1db8f50` · [字段定义](../../DATASET.md)*
