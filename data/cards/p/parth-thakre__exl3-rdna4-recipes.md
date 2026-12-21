# parth-thakre/exl3-rdna4-recipes

⭐ 26 · Shell · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/parth-thakre/exl3-rdna4-recipes) · 个人维护

**在 AMD RX 9070 XT 16GB 上本地运行 Qwen 大模型的脚本集**

一组 shell 脚本与配置，封装 ExLlamaV3（含 14 提交 RDNA4 补丁）与 TabbyAPI，在单张 16 GB AMD RX 9070 XT 上以 EXL3 量化 + DFlash2 投机解码运行 Qwen4-35B-A3B，提供 256k 共享上下文（4 槽位）与原生 1M 上下文两种预设，并附 Qwen3.8-27B 与 Inkling 2 Mini 配置；对外暴露 OpenAI 兼容 API 与 Web UI。限制：仅 Linux，需系统 ROCm 7.x 与 32 GB 内存（小模型 16 GB），Windows 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张 RX 9070 XT 运行 Qwen4-35B-A3B，256k 与 1M 上下文两种预设一键切换
- 封装 ExLlamaV3 RDNA4 补丁 + TabbyAPI，输出 OpenAI 兼容 API 与 Web UI
- 提供 Docker/Podman 容器路径，无需宿主机 ROCm 或 Python
- 附实测吞吐、VRAM/RAM 占用与 needle 检索数据表

## 适用场景

- 在 AMD RDNA4 显卡上搭建本地 OpenAI 兼容 LLM 服务
- 单卡验证超长上下文（最高 1M token）的本地推理
- 16 GB 内存机器上运行 Qwen3.8-27B 或 Inkling 2 Mini

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Wraps upstream ExLlamaV3 (`889cdeb9`, `dev` v1.7.1 + 29) + our 14-commit RDNA4 patch and unmodified TabbyAPI (`4d49
> L92: Serves an OpenAI-compatible API at `http://127.0.0.1:8096/v1` and a web UI at `/ui/`. See `container/README.md` for

## 星数曲线

```mermaid
xychart-beta
    title "parth-thakre/exl3-rdna4-recipes 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 14 --> 27
    line [15, 17, 18, 19, 20, 21, 22, 23, 24, 26]
```

2026-12-04 15 → 2026-12-21 26（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bcdd8bb58e3d` · [字段定义](../../DATASET.md)*
