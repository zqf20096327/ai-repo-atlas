# FrederikRogalski/tinycoral

⭐ 25 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/FrederikRogalski/tinycoral) · 个人维护

**在 Coral Edge TPU 上运行 tinygrad 模型的自研编译器与驱动**

为 Google Coral USB Accelerator 编写的 tinygrad 后端：逆向解析 Edge TPU 指令集，提供自研代码生成器与纯 Python USB 驱动，使 tinygrad 模型通过 DEV=CORAL 直接在设备上执行，运行时不依赖 libedgetpu、TFLite 与 edgetpu_compiler。工作流程包括 uint8 训练后量化、内核选择证明、链式融合与程序生成，生成程序与 Google 编译器输出逐字节一致。作者声明全部代码由 AI agents 编写，人类负责设定目标与决策。限制：仅支持量化 matmul/conv 与特定融合块，attention、norm、RoPE 等在主机运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逆向工程 Edge TPU 指令集，自研代码生成器输出与 edgetpu_compiler 逐字节一致的程序
- 纯 Python USB 驱动（libusb/WinUSB），运行时无需 libedgetpu/TFLite/edgetpu_compiler
- TinyStories-15M 整个 transformer 在设备上运行（batch 256 达 1815 tok/s）
- tinygrad 后端 DEV=CORAL：同一模型代码在其他设备上以位一致结果回退为普通内核

## 适用场景

- 在 Coral USB Accelerator 上运行量化的 tinygrad 模型推理
- 研究 Edge TPU 芯片的指令集与程序格式
- 复现 MNIST、CIFAR-10、TinyStories 在 Edge TPU 上的基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: tinygrad on the Google Coral USB Accelerator (Edge TPU), with a reverse-engineered instruction set, our own code gen
> L43: 3. **Kernel selection** (`coral/select.py`, hooked into tinygrad's codegen) proves from a kernel's AST that it is e
> L61: |`coral/ops_coral.py`, `install.py`, `qops.py`, `select.py`, `chain.py`|the tinygrad backend `DEV=CORAL`|

## 星数曲线

```mermaid
xychart-beta
    title "FrederikRogalski/tinycoral 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-31", "2027-01-02"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-12-04 22 → 2027-01-02 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `77a669c9bede` · [字段定义](../../DATASET.md)*
