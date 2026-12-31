# Licenser/yas

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Licenser/yas) · 个人维护

**自调优 Rust 推理引擎：跨 VRAM/RAM 运行 MoE 大模型**

YAS 是 Rust 编写的自调优 LLM 推理引擎，面向想在单机 VRAM 与系统 RAM 间分配 MoE 专家、运行大模型的用户。其 GLADOS 组件按负载动态决定专家在 VRAM/RAM/NVMe 间的放置；drafter 随 token 生成学习，适应当前 prompt 的推测解码。提供模型目录（yas catalog/install/run），支持 LoRA 加载与自有 GGUF 文件，内置浏览器界面，并以 OpenAI 兼容 API 在 4242 端口提供服务。要求 Linux、RTX 20 及以上 NVIDIA 卡与 CUDA 工具链，需从源码 cargo 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GLADOS 组件自调优专家在 VRAM/RAM/NVMe 间的放置
- drafter 随生成学习，按当前 prompt 自适应推测解码
- 内置模型目录，自动下载模型与 drafter，支持 LoRA 与自有 GGUF 文件
- 提供 OpenAI 兼容 API 与浏览器模型管理界面

## 适用场景

- 在显存不足以容纳整个模型时，用单卡加内存运行 MoE 大模型
- 本地起 OpenAI 兼容 API 供已有客户端直接指向使用
- 通过浏览器下载、切换模型与 LoRA 适配器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: So here is yas. Built from the ground up with the idea of sharing VRAM and RAM from
> L23: to be self tuning.
> L152: Then open <http://localhost:4242>, or point any OpenAI client at `http://localhost:4242/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "Licenser/yas 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `82dc512d259a` · [字段定义](../../DATASET.md)*
