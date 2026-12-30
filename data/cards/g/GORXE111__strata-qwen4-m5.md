# GORXE111/strata-qwen4-m5

⭐ 3 · C++ · MIT · 推送 2026-12-11 · [GitHub](https://github.com/GORXE111/strata-qwen4-m5) · [官网](https://huggingface.co/Linyang787878/Qwen4-35B-A3B-Strata-M5-16GB) · 个人维护 · 中文 README

**在 16 GB MacBook Air 上完整运行 Qwen4-35B-A3B 的本地推理方案**

基于 Strata Metal 引擎的调优分叉，通过专家流式加载将 22.6 GB MoE 权重放入 16 GB 统一内存的 Apple Silicon Mac：热专家驻留 8 GB GPU 区，其余按需从内置 SSD 读取并预取。默认使用 DFlash2 投机解码，引擎优化经 KL 门控验证与参考构建逐位一致；提供 192K 上下文、图像输入，暴露 OpenAI 兼容与 Anthropic 兼容 API 及 Web UI。需约 55 GB 内置 SSD 空间，仅在一台 MacBook Air M5 上实测过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家流式加载：LRU 管理 + 后台预取，93–97% 读命中率
- DFlash2 投机解码，输出与参考构建逐位一致
- 192K 上下文与图像输入，OpenAI/Anthropic 兼容 API
- 提供三种运行模式（投机解码/普通/high reasoning）与停止/健康检查脚本

## 适用场景

- 在 16 GB 内存 Mac 上本地运行完整 Qwen4-35B-A3B
- 本地起服务后用任意 OpenAI 兼容客户端调用
- 数学与代码编辑场景下加速解码

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L19: This project keeps the **complete Balanced expert set** and streams it: the hottest experts live in an 8 GB GPU are
> L64: ~/strata-qwen4-m5/run-qwen4.sh    # starts the server (about 20 s, then a 15 s background warm-up)
> L78: An Anthropic-compatible API and a web UI are served at `http://127.0.0.1:8080`.

## 星数曲线

```mermaid
xychart-beta
    title "GORXE111/strata-qwen4-m5 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ab921e8bd016` · [字段定义](../../DATASET.md)*
