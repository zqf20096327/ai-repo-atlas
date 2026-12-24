# jarojarojaro-jaro/7900-xtx

⭐ 18 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jarojarojaro-jaro/7900-xtx) · 个人维护

**AMD RX 7900 XTX 单卡本地 LLM 搭建与基准教程**

收集在单张 AMD Radeon RX 7900 XTX（24GB, gfx1100）上运行并测量的本地 LLM 搭建方案：每个章节给出完整构建步骤、模型文件、启动脚本、基准结果与原始数据以便复现，示例为 Qwen4-35B-A3B 在 Vulkan 引擎（含 17 个补丁）上达到 254.7 t/s 解码、450,560 上下文。所有数字遵循统一规则：同一张卡、出厂频率、固定基准 qbench、优化仅在输出 MD5 位一致且无单项性能损失超 3% 时计入。脚本与补丁以 MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单卡可复现的搭建：含构建步骤、模型文件、启动脚本与原始数据
- 统一基准规则：固定 qbench、MD5 位一致校验、单项损失≤3% 才计为优化
- Qwen4-35B-A3B 经 Vulkan 引擎加 17 个补丁实现 254.7 t/s、450K 上下文

## 适用场景

- 在 RX 7900 XTX 上搭建本地大模型推理环境
- 复现或校验该卡上的推理速度与长上下文配置
- 参考补丁与启动脚本自行调整 Vulkan 推理引擎

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Setups we run and measure on one AMD Radeon RX 7900 XTX (24 GB, gfx1100, stock clocks). Every section has the exact 
> L5: |section|model|decode|context|engine|

## 星数曲线

```mermaid
xychart-beta
    title "jarojarojaro-jaro/7900-xtx 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10 --> 19
    line [11, 13, 14, 15, 16, 17, 18]
```

2026-12-14 11 → 2026-12-24 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `41fc609e35a6` · [字段定义](../../DATASET.md)*
