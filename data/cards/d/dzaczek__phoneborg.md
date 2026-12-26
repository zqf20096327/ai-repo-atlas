# dzaczek/phoneborg

⭐ 106 · Go · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/dzaczek/phoneborg) · 个人维护

**把闲置安卓手机/电视盒组成 LLM 推理集群的工具**

用 Go 编写的概念验证项目：通过 adb 零接触向旧安卓手机与电视盒部署节点代理，每台设备以 llama.cpp 运行 GGUF 模型，对外暴露一个 OpenAI 兼容端点。控制器负责模型放置、请求路由、会话亲和与故障转移，支持单机、池化、Super Borg 多机协作与跨机分层 Big Brain 模式，并输出 Prometheus 指标与 Grafana 面板。v0 部分 API 未做鉴权，README 明确状态为 proof of concept，接口与文件布局可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- adb 零接触配置：插上 USB 或网络 adb 即自动安装代理并加入集群
- 五种集群模式：单机、语义路由、池并行、Super Borg 分解、Big Brain 分层
- OpenAI 兼容网关，含流式输出、会话亲和、故障转移与温度感知调度
- pbctl CLI 与内置 Web 面板管理节点、池、API key 与用量

## 适用场景

- 把抽屉里的旧手机改造成本地 LLM 推理节点
- 在家用局域网里给多个应用提供统一 OpenAI 兼容接口
- 让 agent 通过 MCP 把手机集群当作后台工具调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: llama.cpp. Clients talk to **one
> L29: PhoneBorg at a glance: API clients and operators call the controller on :18080 (and Ollama apps on :11434). The con
> L25: OpenAI-compatible endpoint**. The controller decides which phone serves which

## 星数曲线

```mermaid
xychart-beta
    title "dzaczek/phoneborg 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 114
    line [21, 23, 39, 47, 54, 60, 62, 63, 73, 78, 83, 84, 86, 87, 89, 90, 91, 96, 97, 98, 99, 102, 104, 106, 106]
```

2026-11-27 21 → 2026-12-26 106（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `328245aea29a` · [字段定义](../../DATASET.md)*
