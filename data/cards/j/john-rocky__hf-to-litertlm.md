# john-rocky/hf-to-litertlm

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/john-rocky/hf-to-litertlm) · [官网](https://john-rocky.github.io/) · 个人维护

**把 HuggingFace 开源 LLM/VLM 转成端侧 LiteRT-LM 格式的转换器**

命令行转换工具：将 Hugging Face 上的开放权重 LLM/VLM 转换为 Google LiteRT-LM 运行时可加载的 .litertlm 文件，覆盖 Android/iOS/macOS/Windows/Linux。已发布 120 个转换条目并附手机与 Mac 上的实测解码速度。支持 Qwen3.5、LFM2.5、granite-4.0-h、Falcon-H1 等混合架构与 LoRA/PEFT 微调仓库的自动合并；拒绝 gated、remote-code 和预量化仓库，对部分 remote-code 架构自带 writer 完成转换。转换后自动跑 8 个测试问题做质量校验，并可用 verify_lock.py 从 lock 文件重建比对字节。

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

- 一条命令转换：uvx hf-to-litertlm <org>/<model>
- 自动合并 LoRA/PEFT 微调仓库
- 转换后内置 8 题质量校验与 lock 文件字节级复验
- 附带 120 条已发布转换及手机/Mac 实测速度清单

## 适用场景

- 把开源模型部署进 Android/iPhone 应用时准备 .litertlm 文件
- 转换自己的微调模型用于端侧推理
- 查询某个开源模型在手机/Mac 上的已测解码速度

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Convert open-weight Hugging Face LLMs and VLMs into `.litertlm` files for Google's LiteRT-LM runtime (Android, iOS, 
> L25: uvx hf-to-litertlm <org>/<model>

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/hf-to-litertlm 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-16", "2026-12-09"]
    y-axis "stars" 29 --> 33
    line [30, 32, 32]
```

2026-11-10 30 → 2026-12-09 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8d2d80274fd3` · [字段定义](../../DATASET.md)*
