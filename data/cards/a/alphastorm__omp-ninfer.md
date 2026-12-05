# alphastorm/omp-ninfer

⭐ 52 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/alphastorm/omp-ninfer) · [官网](https://alphastorm.github.io/omp-ninfer/) · 个人维护

**让编码 agent 会话在 GPU 上跨重启存续的本地推理套件**

为 Oh My Pi 编码 agent 提供 NInfer 推理引擎加 Qwen3.8 27B 模型的限定发行版：通过 OpenAI Responses 的 previous_response_id 将会话续接状态常驻 GPU 并检查点到本地磁盘，服务器重启后恢复会话，无检查点时回退为完整转写重放。运行时监听仅绑定回环、bearer 认证、关闭云模型回退。提供 RTX 5090/4090/3090 三条 Docker 或原生安装通道，各附资格验收回执与基准数据，用清单绑定模型 SHA、容器摘要与验收记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 previous_response_id 与检查点实现跨重启的会话续接状态恢复
- 仅绑定回环、bearer 认证、GPU 不可达时回合失败而非调用云模型
- 清单绑定模型 SHA-256、容器摘要/SBOM、包校验和与验收回执，提供 verify_release.py 校验脚本
- 131,072 token 上下文、DFlash2 投机解码与 JSON-schema 输出

## 适用场景

- 在单张 RTX 3090/4090/5090 上长时间私密运行 Qwen3.8 27B 编码会话
- 编码 agent 服务器重启后恢复原会话而不重发全部转写
- 需要可验证模型/运行时身份链的本地推理部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Oh My Pi is the coding agent. NInfer
> L93: How OMP NInfer works. Oh My Pi, the coding-agent client, owns the truth: transcript, tools, branches, and replay, w
> L95: Oh My Pi (coding-agent client) → OMP NInfer (qualified appliance and release layer) → NInfer

## 星数曲线

```mermaid
xychart-beta
    title "alphastorm/omp-ninfer 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-12-03", "2026-12-05"]
    y-axis "stars" 45 --> 53
    line [47, 46, 48, 49, 50, 51, 52, 52]
```

2026-11-02 47 → 2026-12-05 52（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6c63e0d22234` · [字段定义](../../DATASET.md)*
