# anthony-chaudhary/fak

⭐ 51 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/anthony-chaudhary/fak) · [官网](https://anthony-chaudhary.github.io/fak/showcase.html) · 个人维护

**本地编码模型运行时：在自己电脑上跑模型并通过网关接入编码 agent**

Go 编写的本地推理运行时与网关：`fak up` 按内存探测选择模型档位，自动选择 Metal/CUDA/Vulkan/CPU 后端，在 127.0.0.1:8080 提供 OpenAI 兼容 API；内置零 Python 的 Go+CUDA 引擎，支持 NVFP4/FP8 KV 缓存、批量调度与 GGUF 读取。编码 agent 可经其网关路由，默认 `default_open` 策略，可传入只读 `fail_closed` 策略清单拦截写操作，使提示词保留在本地。macOS/Linux/Windows 均提供安装包，也可 go install 或源码构建（Go 1.26+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行模型并提供 OpenAI 兼容 API（127.0.0.1:8080）
- 网关策略清单：default_open 或只读 fail_closed 拦截写入
- Blackwell GPU 上支持 NVFP4 W4A4 与 FP8 全局 KV 缓存
- 按系统内存自动选择模型档位与加速器（Metal/CUDA/Vulkan/CPU）

## 适用场景

- 在本地为编码 agent 提供不外传提示词的推理后端
- 用只读策略让 agent 查看代码但阻止写操作
- 在 Apple Silicon 或消费级 GPU 上自托管本地 LLM

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: fak is a local coding runtime.
> L7: coding agent through fak’s gateway to enforce a structural safety floor by default
> L20: Silicon, CUDA or Vulkan on Linux and Windows, or CPU) and serves an

## 星数曲线

```mermaid
xychart-beta
    title "anthony-chaudhary/fak 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-15", "2026-11-20", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 41 --> 52
    line [42, 47, 48, 49, 50, 51, 50, 51, 51]
```

2026-11-07 42 → 2026-12-07 51（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `114dcb1393b8` · [字段定义](../../DATASET.md)*
