# chrishayuk/larql

⭐ 1,200 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/chrishayuk/larql) · [官网](https://vindex3.org) · 个人维护

**面向机制可解释性与模型工程的可查询推理引擎**

以 Rust 编写的执行引擎：将 Hugging Face 模型编码为声明计算结构的 VINDEX3 容器后，可通过 LQL 查询语言运行、服务、检查与干预模型计算——包括逐层读取注意力、logit lens、对注意力头/残差/FFN 做因果干预、以可逆补丁编辑权重并导出 GGUF。提供 OpenAI 兼容 API、REPL、JSON 记录输出与回归测试保证结果可复现。支持预编译二进制安装，无需 Rust 工具链；Linux/Windows 路径仅支持 CPU 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LQL 声明式查询：lens、残差捕获、头输出/键行移植等干预语句
- 权重以可逆 .vlp 补丁编辑，移除后数值恢复原状，基础模型不被修改
- 可编译补丁为新容器并导出 GGUF 供 llama.cpp/Ollama 使用
- CPU 与 Metal 后端，优化路径经数值精确性校验

## 适用场景

- 对 transformer 模型做逐层机制分析与因果干预实验
- 以脚本形式复现可解释性研究的数值结果
- 以最小补丁编辑模型行为后导出 GGUF 部署
- 以 OpenAI 兼容 API 本地运行 Hugging Face 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A computational database and execution engine for mechanistic interpretability and model engineering.**
> L5: LARQL runs transformer models, and it lets you query, record, intervene on and
> L18: LARQL can do what an inference engine does: run, chat, serve and benchmark.

## 星数曲线

```mermaid
xychart-beta
    title "chrishayuk/larql 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16"]
    y-axis "stars" 1173 --> 1203
    line [1175, 1179, 1185, 1193, 1195, 1196, 1198, 1199, 1200, 1201, 1198, 1199, 1200, 1199, 1200]
```

2026-11-17 1,175 → 2026-12-16 1,200（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8b54ceaa13d2` · [字段定义](../../DATASET.md)*
