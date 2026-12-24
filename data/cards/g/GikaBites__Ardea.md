# GikaBites/Ardea

⭐ 3 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/GikaBites/Ardea) · [官网](https://ardeasecurity.com) · 组织维护

**自托管 AI 分诊 Elastic Security 告警的本地安全工具**

面向安全运营团队的告警分诊服务：从 Elastic Security 拉取检测告警，由本地 LLM（通过 Ollama 运行）用只读 SIEM 查询逐条调查，在 Web UI 输出四类判定（真实/良性/误报/需人工复核）并引用所依据的日志事件，保留完整调查轨迹。自动关闭由代码级护栏而非 prompt 决定，凭据访问等高危战术转人工。社区版免费支持单个 Elastic 集群，Pro/MSP 付费版提供事件聚合、NIS2 报告、SSO 等功能；许可校验失败不影响分诊与护栏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 只读查询调查告警，数据不出内网
- 代码级护栏决定哪些告警可自动关闭，prompt 注入防护
- 每条判定引用所依据的日志事件并保留调查轨迹
- 推荐 qwen3:30b-a3b MoE 模型，无 GPU 也可运行

## 适用场景

- 为自托管 Elastic Security 告警做自动分诊降噪
- 要求告警数据不离开内网的安全团队
- 从告警证据生成 NIS2 类事件报告草稿

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L34: Ardea pulls new Elastic Security detection alerts, has a local LLM (in Ollama) investigate each one with
> L42: Every verdict cites the log events it is based on, and the full investigation trail is kept. Guardrails in
> L132: |Docker host|Linux with Docker Engine and Docker Compose v2. 2 CPU cores, 4 GB RAM and 10 GB of disk are enough fo

## 星数曲线

```mermaid
xychart-beta
    title "GikaBites/Ardea 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d1128cbfccae` · [字段定义](../../DATASET.md)*
