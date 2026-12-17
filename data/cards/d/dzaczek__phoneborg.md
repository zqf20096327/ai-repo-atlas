# dzaczek/phoneborg

⭐ 91 · Go · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/dzaczek/phoneborg) · 个人维护

**把闲置安卓手机组建成 LLM 推理集群的工具**

PhoneBorg 将多台旧安卓手机与 TV 盒子经 adb 接入 Linux/macOS 宿主机，在每个设备上安装节点代理并运行 llama.cpp 服务 GGUF 模型，对外暴露一个 OpenAI 兼容端点。控制器以单 Go 进程实现网关、注册表、模型目录与调度，支持单机直连、语义路由、并行池、Super Borg 编排、后台任务（jobs/MCP）与跨机 RPC 切层（Big Brain）六种集群模式，具备会话亲和、故障转移、温度规避与模型基准测试，并以 Prometheus/Grafana 输出指标。声明为 proof of concept，API 与指标会变动，v0 部分 API 未鉴权，不可暴露于不可信网络。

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

- adb 零接触配置：插入或网络 adb 发现即自动安装代理并自测基准
- 一个 OpenAI 兼容网关（另含 Ollama API），支持流式、会话亲和与故障转移
- 六种集群模式：单机、语义路由、并行池、Super Borg、Jobs/MCP、Big Brain 跨机切层
- pbctl CLI 与 Web 面板管理节点、池、API 密钥与用量；Prometheus/Grafana 可观测

## 适用场景

- 把抽屉里的旧手机和 TV 盒子变成可用的小模型推理集群
- 为并行小任务提供多设备分担的池化推理
- 用多台手机 RAM 拼合运行超出单机容量的大模型
- 通过 MCP 把集群作为 agent 的工具接入工作流

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: OpenAI-compatible endpoint**. The controller decides which phone serves which
> L27: PhoneBorg at a glance: API clients and operators call the controller on :18080 (and Ollama apps on :11434). The con

## 星数曲线

```mermaid
xychart-beta
    title "dzaczek/phoneborg 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 11 --> 98
    line [18, 19, 21, 23, 39, 47, 54, 60, 62, 63, 73, 78, 83, 84, 86, 87, 89, 90, 91]
```

2026-11-18 18 → 2026-12-17 91（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bd63971c7665` · [字段定义](../../DATASET.md)*
