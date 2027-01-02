# deepseekv5/jutian-agent

⭐ 16 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/deepseekv5/jutian-agent) · [官网](https://deepseekv5.github.io/jutian-agent/) · 个人维护 · 中文 README

**本地优先的桌面 AI 工作台，整合对话、代码与集群代理**

基于 Electron 的桌面 AI 工作台，提供对话、代码模式（文件树、内置终端、逐轮快照可撤销）、多代理集群（总管拆任务、员工互相 @ 接力）与 1–5 个并行子代理。内置 58 个工具直连终端与文件系统，四套推理内核（Pro+/Ultra/Auto/Super）按任务自动路由。不内置模型服务，用户自行配置任意 OpenAI 兼容服务，另提供免 key 免费模型面板。支持 macOS/Windows/Linux 安装包与安卓 APK，数据存本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 58 个内置工具与 MCP 即插即用，Skills 按消息挂载
- 四套推理内核，Super 内核 11 阶段流水线自动路由并记录决策理由
- 免费模型面板：21 个免 key 免费档一键切换
- AI 用 create_extension 工具生成 HTML 界面扩展，iframe 沙箱隔离

## 适用场景

- 在桌面端用自然语言让 AI 直接操作终端与文件完成任务
- 多个子代理并行分工完成调研、开发、审校流程
- 手机扫码远程指挥电脑上的工作台
- 不注册不付费先用免费模型体验 agent 功能

## 场景标签

`AI 助手` `聊天机器人` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **桌面 AI 工作台 — 对话 · 代码 · 集群 · 免费模型**
> L45: 58 个内置工具直连真实终端与文件系统。你说目标,它拆步骤、调工具、验证、给结果。不是建议,是执行。
> L214: 首次使用:**设置 → 推理** 填入任意 OpenAI 兼容服务的地址、密钥与模型名。

## 星数曲线

```mermaid
xychart-beta
    title "deepseekv5/jutian-agent 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [17, 16, 16]
```

2026-12-04 17 → 2027-01-02 16（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `7690cee5f2f9` · [字段定义](../../DATASET.md)*
