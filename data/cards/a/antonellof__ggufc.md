# antonellof/ggufc

⭐ 6 · C · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/antonellof/ggufc) · [官网](https://antonellof.github.io/ggufc/) · 个人维护

**把 GGUF 模型编译为无运行时 C99 代码的提前编译器**

GGUFC 读取一个 GGUF 模型文件与目标 CPU 描述文件，在构建机上提前完成张量布局、缓冲区分配与算子选择，生成约 40 KB 的 C99 工程：张量形状为常量，全部缓冲位于单个静态内存块，tokenizer 与聊天模板生成为查找表，权重以只读方式链接。输出可由任意 C 编译器构建为宿主库、命令行程序或可直接替代 Linux 启动的 arm64 内核镜像。当前支持 llama、qwen2、qwen3、qwen35 架构与 F32/Q8_0/Q4_K_M 权重，README 自述状态为早期，尚未在真实目标硬件上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- GGUF 提前编译为自包含 C99：无 malloc、无运行时解析、RAM 用量编译期可知
- 可生成直接启动的 arm64 内核镜像（QEMU 与 U-Boot booti），无需操作系统与 libc
- 每个构建对固定版本 llama.cpp 逐位置做数值一致性校验（F32 到 1e-3）
- 单镜像可编译多模型：ASR+聊天+TTS 组成语音 agent，以及带反射回路的视觉决策

## 适用场景

- 让设备上电即进入语言模型问答，不启动通用操作系统
- 在裸机、bootloader 或 micro-VM 中以固件形式部署小模型
- 为嵌入式与安全敏感系统生成内存确定、可审计的推理代码

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A compiler for language models. It turns one GGUF model file into plain C99 code that runs that one model on one C
> L47: GGUFC makes those decisions once, ahead of time, on your build machine. You give it a model (`model.gguf`) and a de
> L55: What comes out is about 40 KB of code plus the weights. Any C compiler builds it into a library, a command-line pro

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/ggufc 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 5, 6, 6]
```

2026-12-06 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2cfd5e8874ce` · [字段定义](../../DATASET.md)*
