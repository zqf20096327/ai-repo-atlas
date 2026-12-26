# john-rocky/hf-to-litertlm

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**把 Hugging Face 开源模型转换为端侧 LiteRT-LM 格式的转换器**

命令行转换工具：将 Hugging Face 上的开源权重 LLM/VLM 检查点转换为 LiteRT-LM 运行时使用的 .litertlm 文件，供 Android/iOS/macOS/Windows/Linux 端侧加载。支持 Qwen3.5、LFM2.5、granite-4.0-h、Falcon-H1 等架构的微调仓库，LoRA/PEFT 自动合并；拒绝 gated、remote-code 与预量化仓库，部分 remote-code 架构自带 writer 转换。内置质量门（8 道测试题、输出与原模型比对）与锁文件字节校验，并收录 129 个已发布转换及其手机/Mac 上的实测解码速度。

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

- 一条命令完成 HF 模型到 .litertlm 的转换（uvx hf-to-litertlm）
- 支持文本、视觉、OCR、语音转写、说话人分离与 Kokoro 语音合成等多条转换路线
- 自带质量门：聊天模板模型比对 8 个测试回答，锁文件可重建校验字节一致
- 发布 129 个已转换模型清单及手机/Mac 解码速度实测数据

## 适用场景

- 在 Android/iOS 应用中离线加载开源大模型
- 把自训练的微调模型（含 LoRA）打包为端侧推理文件
- 在手机或 Mac 上复现并对比模型的端侧解码速度

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L84: `convert.py` handles finetunes of Qwen3.5, LFM2.5, MiniCPM5, granite-4.0-h, Falcon-H1 and Nemotron-H, and every den
> L92: ## Converted models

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6310f1f9d062` · [字段定义](../../DATASET.md)*
