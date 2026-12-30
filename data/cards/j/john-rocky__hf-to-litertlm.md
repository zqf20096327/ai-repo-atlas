# john-rocky/hf-to-litertlm

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**把 Hugging Face 开源 LLM/VLM 转换为端侧 LiteRT-LM 文件的转换器**

一个模型格式转换工具：读取 Hugging Face 上的开源权重仓库（LLM、VLM、OCR、说话人分离、语音合成等检查点），输出可在 Google LiteRT-LM 运行时上运行的 .litertlm 文件，覆盖 Android/iOS/macOS/Windows/Linux。支持 LoRA/PEFT 微调权重自动合并，拒绝 gated、remote-code 与预量化仓库；转换后用锁文件校验字节一致，并对 chat 模板模型运行 8 个测试问题做输出比对。已发布 129 个转换结果并附带在手机与 Mac 上实测的解码速度表。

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

- 一键命令 uvx hf-to-litertlm 完成 PyPI 包路径转换
- LoRA/PEFT 微调仓库自动合并；拒绝 gated 与 remote-code 仓库并说明原因
- 锁文件校验（verify_lock.py）重建文件并逐字节比对 MATCH
- 已发布 129 个转换，附手机/Mac 端解码速度数据表

## 适用场景

- 把开源模型转成 .litertlm 嵌入 Android/iOS 应用
- 转换自己在 Hugging Face 上发布的微调模型用于端侧运行
- 查询某开源模型在手机 GPU/NPU 上的实测解码速度

## 场景标签

 · 领域:AI 基础设施/模型转换工具

## 证据(README 行号)

> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L66: uvx hf-to-litertlm <org>/<model>
> L86: `convert.py` handles finetunes of Qwen3.5, LFM2.5, MiniCPM5, granite-4.0-h, Falcon-H1 and Nemotron-H, and every den

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/hf-to-litertlm 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-24", "2026-12-30"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-12-01 32 → 2026-12-30 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `84115325ec21` · [字段定义](../../DATASET.md)*
