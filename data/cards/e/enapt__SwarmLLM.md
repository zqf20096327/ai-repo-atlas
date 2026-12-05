# enapt/SwarmLLM

⭐ 95 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**本地运行开源聊天模型，多台电脑联网协作运行大模型**

基于 Rust 的桌面应用，提供网页聊天界面与 OpenAI/Anthropic 兼容 API，运行来自 Meta、Google、Alibaba 等的开放模型；当单个机器装不下模型时，多台电脑经互联网组成 swarm，按层切分模型接力推理。支持 Windows/macOS/Linux 二进制包、.deb/.rpm 与 Docker 镜像，自动更新（Docker 与 .deb/.rpm 除外）。限制：需保持联网参与 swarm，Intel 芯片 Mac 暂不支持，旧处理器需 baseline 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容 API，可接入 Claude Code、Home Assistant 等工具
- 模型按层切分、多机接力推理，可运行 27–70B 参数模型
- 无中央服务器，节点自动发现（基于 libp2p），模型分片到达时校验
- 支持 Private Mode，本地运行时对话不离开本机

## 适用场景

- 在自己电脑上获得不外传的私人聊天助手
- 给 Claude Code 等编码工具接一个本地模型后端
- 把家里的多台电脑组成一组运行大模型
- 接入支持 OpenAI API 的自建应用与 agent

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: SwarmLLM is a free app that gives you a ChatGPT-style assistant running on
> L15: SwarmLLM team up over the internet and run it together, each holding part of
> L113: - **Your own apps, agents and smart home.** Anything that works with OpenAI's

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-05"]
    y-axis "stars" 59 --> 98
    line [70, 62, 82, 84, 85, 86, 87, 88, 90, 91, 93, 94, 95, 95]
```

2026-11-02 70 → 2026-12-05 95（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `de7a2f1a5732` · [字段定义](../../DATASET.md)*
