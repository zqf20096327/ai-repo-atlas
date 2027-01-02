# speleoalex/myagent

⭐ 11 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/speleoalex/myagent) · 个人维护

**自托管离线个人 AI 助手：本地模型+离线知识库+IoT 控制**

运行在自有小机器（Jetson Orin、mini PC、Mac）上的个人 AI 助手平台，围绕 4B 本地模型设计，断网可用。多个 agent 各有分工（图书员/程序员/系统管理员/插画师等），自带工具并可在后台交接任务；离线知识库基于 Wikipedia ZIM（Kiwix）与自建文档并引用出处；支持扫描局域网并控制 Home Assistant、Shelly、Tasmota 等设备。通过浏览器、Telegram、邮件、语音交互。云模型可选，启用个人信息掩码。MIT 许可，个人维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 断网可用的完整路径：本地 4B 模型 + Wikipedia ZIM 离线库 + 图片生成
- 多 agent 分工与后台任务交接，可自写/自改工具并支持还原点
- 云模型调用时在本地对姓名、电话、IBAN 等做占位符掩码
- 扫描局域网并对接 Home Assistant/Shelly/Tasmota 智能家居设备

## 适用场景

- 在断网环境（船只、山间小屋、隔离实验室）获得 AI 问答与文档检索
- 在家用小机器上自托管助手并控制智能家居设备
- 敏感文档不出楼的机构内离线查阅手册与资料
- 通过 Telegram/邮件接收定时提醒与自动检查结果

## 场景标签

`AI 助手` `多智能体` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L5: MyAgent is a personal AI assistant that lives on a small computer of your own
> L8: computer, so it keeps working with no internet connection. Connect it to a
> L23: - **Several agents, each with its own job.** A librarian, a coder, a system

## 星数曲线

```mermaid
xychart-beta
    title "speleoalex/myagent 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-26", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-21 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `660fa12ab7d3` · [字段定义](../../DATASET.md)*
