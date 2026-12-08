# angrysky56/mcp-logic

⭐ 48 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/angrysky56/mcp-logic) · 个人维护

**面向 AI 客户端的一阶逻辑推理 MCP 服务器（Prover9/Mace4）**

基于 Python MCP 协议的服务器，向 Claude Desktop、Codex 等 AI 客户端提供 9 个逻辑工具：Prover9 定理证明、Mace4 有限模型与反例查找、公式语法校验、范畴论公理与交换图验证、HCC 命题偶然性检查、基于 VFE 的溯因解释排序。v0.4.0 加入板载 3B 参数 LLM（TwIL-LM3 GGUF），可用自然语言端到端完成形式化、求解与解释。安装脚本自动下载构建 LADR 与依赖；LLM 加速按平台自动选择 CUDA/Metal/CPU，模型懒加载，可用 --no-advisor 关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个 MCP 工具覆盖定理证明、模型/反例查找、语法校验、范畴论推理
- 板载 TwIL-LM3 3B LLM 以自然语言端到端求解逻辑问题
- 按平台自动检测 GPU 并编译 llama-cpp-python（CUDA/Metal/CPU 回退）
- 模型懒加载，prove/find_model 调用不占用显存

## 适用场景

- 在 Claude Desktop 或 Codex 中直接用自然语言提问逻辑问题并获得证明
- 验证一阶逻辑论证的有效性或寻找反例
- 校验公式语法并对命题公式做偶然性检查
- 对范畴论交换图生成 FOL 前提并证明交换性

## 场景标签

 · 领域:AI 工具集成/形式逻辑

## 证据(README 行号)

> L5: An MCP server for automated first-order logic reasoning using Prover9, Mace4, and an onboard reasoning LLM.
> L129: Add to your Claude Desktop MCP config (auto-generated at `claude-app-config.json`):
> L146: Register the stdio server globally with absolute paths:

## 星数曲线

```mermaid
xychart-beta
    title "angrysky56/mcp-logic 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-07", "2026-12-08"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-11-08 47 → 2026-12-08 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `92341936f5d0` · [字段定义](../../DATASET.md)*
