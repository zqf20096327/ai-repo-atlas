# siriwiz/wizza-engine

⭐ 193 · C++ · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/siriwiz/wizza-engine) · [官网](https://wizzaengine.netlify.app/) · 个人维护

**本地 LLM 推理引擎，支持 OpenAI/Anthropic 兼容 API**

Wizza Engine 是一个本地大模型推理引擎，Windows 提供 Wizza Desktop 图形界面与分卷下载包，Linux 提供服务器脚本与离线源码构建（bash build-linux.sh）。内置 AutoTune 检测 GPU、CPU 与内存自动调参，Auto Pack 在首次使用时准备模型分片。对外暴露 OpenAI/Anthropic 兼容 API（127.0.0.1:8090/v1），配套四个模型的 GGUF 量化版本下载。要求 NVIDIA 驱动，模型 GGUF 需另行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AutoTune 检测 GPU/CPU/内存并自动调优
- 提供 OpenAI 与 Anthropic 兼容 API
- 支持多模型多档 GGUF 量化，按显存/内存选择
- Windows 桌面端与 Linux 脚本/源码构建两种形态

## 适用场景

- 在本地 GPU 上运行 Qwen 等开源大模型
- 给 OpenAI 兼容客户端提供本地 API 端点
- 按 VRAM 条件选择合适的量化模型离线使用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10:  API OpenAI + Anthropic
> L30: Use a current NVIDIA driver. Download your target GGUF separately and keep all shards together with their original 
> L40: Open Studio or point an OpenAI-compatible client at `http://127.0.0.1:8090/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "siriwiz/wizza-engine 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 210
    line [22, 86, 104, 146, 166, 193, 193]
```

2026-12-26 22 → 2027-01-02 193（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `361c1c76f0cc` · [字段定义](../../DATASET.md)*
