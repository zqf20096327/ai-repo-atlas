# jraw95/llama-flashalign

⭐ 5 · C++ · MIT · 推送 2026-12-12 · [GitHub](https://github.com/jraw95/llama-flashalign) · 个人维护

**llama.cpp 运行时去对齐工具：不改权重加载控制向量**

针对 llama.cpp 的运行时 abliteration 工具：本地从量化 GGUF 提取小型控制向量（Rank-2 约 17 KB），以自描述 GGUF 存储，通过 llama-server 的 --control-vector 参数在推理时施加 ReLU 门控正交投影，不修改模型权重。需对 llama.cpp 应用补丁并用 CMake 编译，支持 Vulkan/CUDA/Metal 后端。README 给出基准数据、CLI 参数表与五步 quickstart。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地从量化模型直接提取控制向量（15 层 4 dose 扫描 230 秒）
- 17 KB 自描述 GGUF 控制向量，运行时加载无需改权重
- ReLU 单侧门控设计以保留 speculative decoding 的 draft 接受率
- 提供 CLI 提取工具与 llama-server 补丁，附单元测试与评测脚本

## 适用场景

- 在本地 llama.cpp 推理中降低模型拒答行为而不重新烘焙权重
- 扫描不同层与 dose 寻找最优控制向量配置
- 保持 DFlash2 投机解码接受率的同时调整模型行为

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  llama-flashalign · Runtime abliteration for llama.cpp
> L9:  llama.cpp patch required
> L95: Use a fresh checkout. The installer applies the patch, copies the extractor and registers its CMake target. For CUD

## 星数曲线

```mermaid
xychart-beta
    title "jraw95/llama-flashalign 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-19"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-14 4 → 2026-12-19 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `5bbfebc529c3` · [字段定义](../../DATASET.md)*
