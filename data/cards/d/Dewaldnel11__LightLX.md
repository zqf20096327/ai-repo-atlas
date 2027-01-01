# Dewaldnel11/LightLX

⭐ 17 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Dewaldnel11/LightLX) · 个人维护

**在 Apple Silicon 上从磁盘流式运行超内存 Hugging Face 模型**

基于 MLX 的本地推理工具：按模型大小与架构自动选择三种模式——装得进内存的整载 GPU 推理、逐层流式读取的 dense/MoE 通用流式引擎，以及针对 753B GLM-5.2 的专属 MoE 流式引擎。核心机制是按需用 os.pread 直读 safetensors 分片，MoE 每 token 仅加载路由选中的 top-k 专家，常驻骨架（嵌入/路由/共享专家）钉在内存以免重复流式读取。附带代码 Agent：文件读写、shell、MCP、子代理、技能与记忆。仅支持 Apple Silicon，Python 3.10+，流式速度受磁盘带宽约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从磁盘逐层流式读取权重，运行装不进 RAM 的 dense 与 MoE 模型
- MoE 每 token 仅读取路由激活的 top-k 专家，减少 I/O
- 内置 Agent：文件操作、bash、web 搜索、MCP 工具、子代理与计划-审批流程
- 复用 mlx-lm 上游前向计算，流式输出与原生位级一致

## 适用场景

- 在 Mac 上以全精度运行超出内存容量的模型
- 本地对话与代码 Agent 场景下使用多种后端（MLX/Ollama/LM Studio/OpenAI 兼容服务）
- 利用 MoE 稀疏性降低磁盘读取量以流式推理大模型

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **Run models too big for your RAM on Apple Silicon — any Hugging Face model that
> L26: - **Generic streaming** — any mlx-lm-supported model **too big for RAM**, now **dense
> L21: Three modes, auto-selected by size then architecture:

## 星数曲线

```mermaid
xychart-beta
    title "Dewaldnel11/LightLX 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-01"]
    y-axis "stars" 16 --> 19
    line [18, 17, 17]
```

2026-12-03 18 → 2027-01-01 17（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `79c153ebef46` · [字段定义](../../DATASET.md)*
