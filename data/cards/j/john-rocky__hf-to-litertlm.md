# john-rocky/hf-to-litertlm

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**把 Hugging Face 开源 LLM/VLM 转换为 LiteRT-LM 端侧格式**

面向想在 Android/iOS/macOS/Windows/Linux 应用中运行开源模型的开发者：一条命令把 Hugging Face 上的开源权重模型转换为 .litertlm 文件，供 Google LiteRT-LM 运行时加载。仓库维护了 118 个已发布转换的清单，多数附带手机与 Mac 上的实测解码速度；convert.py 自动合并 LoRA/PEFT，拒绝 gated、remote-code 与预量化仓库，并转换后用 8 个测试问题自检。混合架构家族需克隆仓库本地运行。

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

- uvx 一条命令完成 Hugging Face 模型到 .litertlm 的转换
- 118 个已发布转换清单，附手机与 Mac 实测 tokens/s
- 自动合并 LoRA/PEFT 微调仓库
- verify_lock.py 从 lock 文件重建并逐字节校验转换结果

## 适用场景

- 把微调过的开源模型带到手机或桌面应用中离线运行
- 在已发布转换清单中查找目标模型的端侧版本与实测速度
- 批量整理转换 recipe 并验证产物一致性

## 场景标签

 · 领域:AI 基础设施/模型转换工具

## 证据(README 行号)

> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L7: If you want an open model in an Android or iPhone app, look for it in the list of converted models first. If it isn'
> L41: `convert.py` handles finetunes of Qwen3.5, LFM2.5, MiniCPM5, granite-4.0-h, Falcon-H1 and Nemotron-H, and every den

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/hf-to-litertlm 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-12-08"]
    y-axis "stars" 29 --> 33
    line [30, 32, 32]
```

2026-11-08 30 → 2026-12-08 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `09cd4519e464` · [字段定义](../../DATASET.md)*
