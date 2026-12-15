# weih97837-design/densillion

⭐ 4 · C++ · MIT · 推送 2026-12-13 · [GitHub](https://github.com/weih97837-design/densillion) · 个人维护

**在 Windows 单张 Blackwell GPU 上运行 Qwen4-35B-A3B 的推理引擎**

面向 Windows x64 与单块 NVIDIA Blackwell GPU（compute capability 12.0）的推理服务器，仅支持 Qwen4-35B-A3B 一个模型，不支持多 GPU 与 Linux/macOS。核心机制是 QuarkKV 压缩 KV cache（键 3 bit、值 2 bit，约 4.5 KB/token），放不进 VRAM 的专家权重与压缩 KV 块驻留系统 RAM，经 PCIe 读取并带 VRAM 缓存。服务器提供 OpenAI 与 Anthropic 兼容 API、最多 8 路并发批量解码、分块读取 prompt 不中断解码、以及 VRAM→RAM→SSD 三级会话缓存，附带网页监控界面。以 Windows x64 压缩包形式发布，含 Python 服务端脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QuarkKV 压缩 KV cache，约 4.5 KB/token，比 NVFP4 少约 30% 显存
- 压缩 KV 块驻留系统 RAM 并带 VRAM 缓存，KV 显存占用从 9.0 GiB 降至 2.9 GiB
- 提供 OpenAI 与 Anthropic 兼容 API 及网页监控/聊天界面
- 会话三级缓存（VRAM→RAM→SSD），重启后可从 SSD 恢复会话

## 适用场景

- 在 RTX 5090 上本地运行 Qwen4-35B-A3B 长上下文推理
- 处理最长约 98 万 token 的长文档检索与推理任务
- 同时维持多路长会话的本地推理服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L6: > **Densillion is for Windows with Qwen4 only, on one GPU.** It supports Windows x64, the Qwen4-35B-A3B model and an
> L12: Densillion runs Qwen4-35B-A3B on one NVIDIA Blackwell GPU (compute capability 12.0, such as the RTX 5090) under Win
> L13: The experts that do not fit in VRAM stay in system RAM, and so do QuarkKV's compressed KV blocks. The server speaks

## 星数曲线

```mermaid
xychart-beta
    title "weih97837-design/densillion 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-15 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `91a545f32871` · [字段定义](../../DATASET.md)*
