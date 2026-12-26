# chrishayuk/larql

⭐ 1,202 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/chrishayuk/larql) · [官网](https://vindex3.org) · 个人维护

**可查询与干预模型计算过程的机制可解释性推理引擎**

以 Rust 编写的计算数据库与执行引擎：将模型编码为声明计算内容的 VINDEX3 容器，通过 LQL 声明式查询语言运行、探测、记录并干预推理过程。支持残差/注意力头捕获、logit lens、因果干预、以可逆补丁形式编辑权重并导出 GGUF；同时提供 run/chat/serve/benchmark 等推理引擎功能与 OpenAI 兼容 API。提供 macOS/Windows 预编译二进制与源码构建，无需 Rust 工具链即可安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LQL 声明式语言支持探测、干预与权重补丁（.vlp，可逆且不改原模型）
- VINDEX3 容器统一运行、serve、检查与编辑
- OpenAI 兼容 API（larql serve）与 JSON 逐行机器可读输出
- CPU 与 Metal 后端，无 CUDA 后端

## 适用场景

- 逐层追踪某 token 在模型内部何时被确定为答案
- 通过补丁编辑修正模型行为并导出 GGUF 给 llama.cpp/Ollama
- 复现 induction heads 等经典可解释性实验的数值
- 以 OpenAI 兼容接口本地运行小型 Hugging Face 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A computational database and execution engine for mechanistic interpretability and model engineering.**
> L5: LARQL runs transformer models, and it lets you query, record, intervene on and
> L18: LARQL can do what an inference engine does: run, chat, serve and benchmark.

## 星数曲线

```mermaid
xychart-beta
    title "chrishayuk/larql 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1197 --> 1203
    line [1198, 1199, 1200, 1201, 1198, 1199, 1200, 1199, 1200, 1202, 1201, 1202, 1202]
```

2026-11-27 1,198 → 2026-12-26 1,202（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3800e6aed0d2` · [字段定义](../../DATASET.md)*
