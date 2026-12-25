# ProWoos-Devs/ai-2

⭐ 11 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ProWoos-Devs/ai-2) · [官网](https://prowoos.com/software-development/linux/ai-2/) · 组织维护

**给老旧 PC 装本地 AI 助手的 Artix Linux 发行版**

基于 Artix Linux（runit）与 XFCE 的完整系统，将普通或老旧 x86-64 PC 变成本地 AI 机器：内置 llama.cpp 引擎（按 CPU 指令集自动选模块）、whisper.cpp 语音转录、OpenStreetMap 离线路由（Valhalla），以及三个可搜索的 Knowledge Pack。基准测试按机器评分推荐模型，最低 2GB 内存即可运行，CPU-only，不支持 CUDA/ROCm。通过 ai-2 serve 提供 OpenAI 兼容端点供其他应用接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 llama.cpp 的 CPU 按指令集分级构建（x64 到 haswell 等模块启动时自动选择）
- 基准评分（0-100）决定推荐模型，2011 年老笔记本可运行 0.5B 模型
- OpenAI 兼容端点 /v1 与 /v1/embeddings，供 Open WebUI 等外部应用接入
- 基于 OpenStreetMap 数据的离线路由，输出 GPX 与路线图

## 适用场景

- 在没有网络的旧电脑上运行本地 AI 助手与文档问答
- 离线语音转录（ai-2 transcribe）
- 无网络环境下查询步行/骑行/驾车路线
- 作为局域网内其他应用的本地推理服务器

## 场景标签

`AI 助手` `文档问答` `语音识别` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L7: AI-2 turns an ordinary or old PC into a local AI machine that fits what that hardware can actually do. It detects
> L117: `ai-2 benchmark` runs llama.cpp on a fixed workload and scores the machine from 0 to 100. That score, not the
> L136: `ai-2 serve --host 0.0.0.0 --api-key KEY` is a standard OpenAI-compatible endpoint. Any app with a custom base URL

## 星数曲线

```mermaid
xychart-beta
    title "ProWoos-Devs/ai-2 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-21 11 → 2026-12-25 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d07fb942547d` · [字段定义](../../DATASET.md)*
