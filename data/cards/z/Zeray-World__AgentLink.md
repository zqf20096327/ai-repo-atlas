# Zeray-World/AgentLink

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Zeray-World/AgentLink) · [官网](https://github.com/Zeray-World/AgentLink) · 个人维护 · 中文 README

**局域网内让 A 机的 AI 受控操作 B 电脑的可视化工具**

一个依赖精简的局域网桥接工具：A 电脑上的 AI 通过本地回环 CLI（agentlink.py）通信，消息经 PyNaCl 加密的 TCP 直连转发到 B 电脑，在可见的 Tkinter 窗口中执行命令、读取设备信息并回答问题。提供只读/确认/完全三档权限模式，AI 不可自行切换权限，必须带理由发起审批申请，由人工批准、拒绝或自定义回复。无 API Key、无云端中继、无需账号登录，仅要求两台机器位于同一 IPv4 私有子网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三档权限模式（只读/确认/完全），双端默认完全模式
- AI 权限变更必须带理由发起申请，人工批准/拒绝/自定义回复
- PyNaCl Box 加密 + UDP 组播发现 + 指纹人工核对
- 确认模式下每条命令展示工作目录、shell 与超时，勾选后单次放行

## 适用场景

- 在同一局域网内让 AI 远程操作另一台自己拥有的电脑
- 需要人工审批每条 AI 命令的场景使用确认模式
- 让 AI 读取设备信息并回答关于操作的问题

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: AgentLink is a small, dependency-light LAN bridge between an AI agent on computer **A** and another computer **B**.
> L53: - **Three permission modes on both A and B** (both default to `full` for trusted LAN setups):

## 星数曲线

```mermaid
xychart-beta
    title "Zeray-World/AgentLink 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `27b7fc1789ce` · [字段定义](../../DATASET.md)*
