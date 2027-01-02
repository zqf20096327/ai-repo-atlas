# domdoss/Warden

⭐ 178 · HTML · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/domdoss/Warden) · [官网](https://aionsystems.ca) · 个人维护

**本地优先的个人桌面 AI 助手，代用户操作电脑**

Warden 是一个运行在用户自己硬件上的桌面 AI 助手，提供浏览器自动化、桌面控制、命令执行、文件与邮件/日历管理、语音交互等能力。架构采用多 seat 设计：主 seat（Warden/Atlas）负责应答与执行，Iris 处理邮件日程、Vulkan 承接重型生成。默认通过本地 Strata 引擎与 Ollama 运行本地模型（默认 seat 模型为 Qwen4-35B-A3B MoE），可按角色混入云端模型；工具按回合动态排序注入上下文，子代理由确定性 churn 检测器监督。以 fork 形式来自 dockbox.dev 项目，提供 ISO 镜像下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：默认经 Strata 引擎与 Ollama 在用户硬件上运行本地模型
- 多 seat 架构：主 seat 直接执行，子任务委托给专职 seat（Iris/Vulkan/Artemis 等）
- 桌面级能力：浏览器自动化、鼠标键盘控制、shell、文件、邮件与日历
- 确定性 churn 检测器在代码层监督后台子代理任务

## 适用场景

- 在本地硬件上运行一个能操作浏览器、文件与终端的个人助手
- 用本地小模型路由 + 云端大模型承接重型生成的混合工作流
- 通过邮件、日历、语音等多渠道与助手交互

## 场景标签

`AI 助手` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L36: Warden is a hands-on desktop assistant that actually does the work — it browses the web, manages files, runs comman
> L62: Warden is a personal AI assistant that lives on your desktop. It is **local-first and cloud-friendly**: local model

## 星数曲线

```mermaid
xychart-beta
    title "domdoss/Warden 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-17", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 170 --> 179
    line [171, 174, 175, 176, 177, 178, 178]
```

2026-12-04 171 → 2027-01-02 178（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `028065c25b92` · [字段定义](../../DATASET.md)*
