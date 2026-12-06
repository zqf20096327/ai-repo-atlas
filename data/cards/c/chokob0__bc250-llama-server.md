# chokob0/bc250-llama-server

⭐ 3 · Shell · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/chokob0/bc250-llama-server) · 个人维护

**AMD BC-250 显卡上的 llama.cpp 推理服务器调优部署方案**

面向 AMD BC-250（Cyan Skillfish, gfx1013, 16 GB GDDR6）调优的 llama.cpp llama-server 部署仓库，提供四个 Vulkan 补丁、路由预设、systemd 服务与基准数据。性能提升主要来自配置项：全层 GPU 加载、flash attention、q8_0 KV cache、backend-sampling、load-on-startup 等。要求 40 CU 解锁（不在仓库范围内）、GPU governor、Mesa RADV 25.1+、Fedora 环境。通过 OpenAI 兼容 API 暴露服务，同一时刻只驻留一个模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个针对 BC-250 Vulkan 后端的 llama.cpp 补丁
- 路由预设与 systemd 服务一键部署（install.sh）
- 附带 benchmark 日志与逐参数测量注释
- OpenAI 兼容 API（8080 端口），支持多模型预设切换

## 适用场景

- 在 BC-250 板卡上本地部署 LLM 推理服务
- 为 Home Assistant / Open WebUI / n8n 提供本地 OpenAI 兼容后端
- 复现或验证 BC-250 上的推理基准数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: llama.cpp `llama-server` tuned for the **AMD BC-250** (Cyan Skillfish, gfx1013, 16 GB unified GDDR6):
> L4: four small Vulkan patches, router presets, a systemd service and the benchmarks behind every setting.
> L74: Clients use the OpenAI API at `http://<board>:8080/v1` with that key and pick a preset with

## 星数曲线

```mermaid
xychart-beta
    title "chokob0/bc250-llama-server 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `27344657baf0` · [字段定义](../../DATASET.md)*
