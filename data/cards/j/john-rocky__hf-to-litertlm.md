# john-rocky/hf-to-litertlm

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**把 Hugging Face 开源 LLM/VLM 转成端侧 LiteRT-LM 格式**

一个 Python 转换工具与已发布转换清单：将 Hugging Face 上的开源权重模型（聊天、推理、视觉、OCR、语音转写、翻译等）转换为 Google LiteRT-LM 运行时使用的 .litertlm 文件，目标平台覆盖 Android/iOS/macOS/Windows/Linux。仓库列出 123 个已发布转换及在手机和 Mac 上实测的解码速度，支持 int8/int4 等量化 recipe、LoRA/PEFT 微调合并，并提供 lock 文件重建校验与对话模型质量门（8 问测试）。转换可通过 PyPI 包一条命令完成，混合架构需克隆源码。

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

- 一条命令将 HF 开源模型转换为 .litertlm 端侧格式（uvx hf-to-litertlm）
- 123 个已发布转换附手机/Mac 实测解码速度表
- 自动合并 LoRA/PEFT 微调，拒绝 gated 与 pre-quantized 仓库并说明原因
- lock 文件字节级重建校验与 8 问对话质量门

## 适用场景

- 把开源模型集成进 Android/iOS 应用前转换为端侧格式
- 查找某模型是否已有实测速度的转换版本
- 在 Mac 上用 uvx 直接试运行已发布模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # hf-to-litertlm
> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L54: That runs `convert.py` from PyPI and writes the `.litertlm` file under `./out`. The hybrid families (granite-4.0-h,

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/hf-to-litertlm 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-23 32 → 2026-12-22 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `68ee61b730b4` · [字段定义](../../DATASET.md)*
