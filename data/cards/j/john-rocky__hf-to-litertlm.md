# john-rocky/hf-to-litertlm

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**将 Hugging Face 开源 LLM/VLM 转换为端侧 .litertlm 文件的转换器**

一个自定义转换工具：读取 Hugging Face 上的开源权重模型（含 LoRA/PEFT 微调仓库，自动合并），生成可在 Google LiteRT-LM 运行时上运行的 .litertlm 文件，覆盖 Android/iOS/macOS/Windows/Linux 平台。仓库列出 129 个已发布转换及在手机和 Mac 上实测的解码速度。转换带质量门控：聊天模型需通过 8 个测试问题中的至少 6 个，拒收 gated、remote-code 与预量化仓库；提供 lock 文件校验可复现性，以及 GPU 图重写、说话人分离、语音合成、OCR 等多条转换路线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 129 个已发布转换，附手机与 Mac 实测 tok/s 数据
- 转换质量门控：8 题问答基准与 CPU float32 对照校验
- verify_lock.py 从 lock 文件重建并逐字节比对，保证可复现
- GPU 图重写（fast.py/decode_form.py）与 NPU 编译产物

## 适用场景

- 把开源模型打包进 Android/iOS 应用做端侧推理
- 为微调后的模型生成可复现的端侧部署文件
- 按设备实测速度挑选适合手机运行的模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L66: uvx hf-to-litertlm <org>/<model>
> L86: `convert.py` handles finetunes of Qwen3.5, LFM2.5, MiniCPM5, granite-4.0-h, Falcon-H1 and Nemotron-H, and every den

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/hf-to-litertlm 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-27 32 → 2026-12-26 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `88868714a5a9` · [字段定义](../../DATASET.md)*
