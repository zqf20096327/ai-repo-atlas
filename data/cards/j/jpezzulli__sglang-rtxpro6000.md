# jpezzulli/sglang-rtxpro6000

⭐ 217 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/jpezzulli/sglang-rtxpro6000) · [官网](https://msoexpert.com) · 个人维护

**单卡 RTX PRO 6000 上运行 Qwen3.8 长上下文推理的 SGLang 派生运行时**

面向 NVIDIA RTX PRO 6000 Blackwell 96GB（SM120）单卡的 SGLang 派生 LLM 推理运行时，加载 Qwen3.8 Flash-Next NVFP4 检查点并使用其原生 NEXTN 预测头与 FR-Spec 投机解码，支持最高 524,288 token 上下文。通过 GPU/系统内存（HiCache，默认 32GB）/NVMe（NIXL FILE）三级缓存实现跨重启的会话状态恢复。提供预构建容器与源码构建两种安装方式，并附推理、工具调用、长上下文等验证测试。两 GPU 启动尚待现场确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单卡支持最高 524,288 token 上下文与 HiCache/NIXL 跨重启缓存恢复
- FR-Spec 投机解码：NEXTN 预测头起草、目标模型全词表验证
- 提供预构建容器与源码构建两种安装路径，附 beta 配置生成器
- 验证套件覆盖推理、工具调用、视觉、长上下文与性能测试

## 适用场景

- 在单张 RTX PRO 6000 上本地部署长对话与编码 agent 工作流
- 需要跨服务器重启恢复会话缓存的多轮工具调用场景
- 本地运行 coding agent 并复用长对话前缀

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Run long conversations, coding agents, and tool-heavy workflows on one NVIDIA RTX PRO 6000 Blackwell. Penny Royal pa
> L51: |Prebuilt container|Download the launch files and run the tested image. Your configuration, weights, and caches liv
> L52: |Native|Build the runtime and get the weights, then launch Flash-Next with FR-Spec.|

## 星数曲线

```mermaid
xychart-beta
    title "jpezzulli/sglang-rtxpro6000 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05"]
    y-axis "stars" 172 --> 221
    line [189, 176, 195, 196, 199, 200, 201, 202, 204, 206, 212, 213, 214, 215, 217]
```

2026-11-02 189 → 2026-12-05 217（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cbb4f5c5f8cb` · [字段定义](../../DATASET.md)*
