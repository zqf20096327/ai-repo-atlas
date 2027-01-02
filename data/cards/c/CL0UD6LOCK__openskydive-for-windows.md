# CL0UD6LOCK/openskydive-for-windows

⭐ 12 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/CL0UD6LOCK/openskydive-for-windows) · 个人维护 · 中文 README

**Windows 11 桌面 Computer Use agent：语音/文字指挥第二光标操作电脑**

面向 Windows 11 x64 的开源 Computer Use agent，以 MSI 安装包分发：用户用文字或语音下达任务，应用通过可见的第二光标在桌面应用中执行点击、输入、跨应用操作，可随时暂停或按 Esc 接管。模型调用通过环境变量或设置界面配置，覆盖 17 家服务商及 OpenAI 兼容端点，本地模型走 Ollama/LM Studio；任务类操作要求支持图像输入与 JSON 输出的多模态模型。截图、指令与控件元数据默认会发送给所配置的服务商。源码以 .NET 构建，MIT 许可，与 Skydive 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 第二光标可视化执行，支持暂停修改计划与 Esc 接管
- 17 家模型服务商配置表 + OpenAI 兼容自定义端点 + Ollama/LM Studio 本地模型
- 语音听写依赖 Windows 语音包，界面支持英文/简体中文切换
- 自动更新校验 SHA-256，本地失败报告不上传

## 适用场景

- 用自然语言让 AI 代为完成桌面应用中的多步操作
- 无障碍场景下通过语音与听写驱动电脑
- 在游戏中让 agent 完成定位、点击类任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Type or speak a task. Watch a second cursor work across your Windows apps.**
> L5:  An independent, open-source Computer Use agent inspired by Skydive.
> L66: |Provider|Windows environment variable|Default model · override|

## 星数曲线

```mermaid
xychart-beta
    title "CL0UD6LOCK/openskydive-for-windows 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2027-01-01 9 → 2027-01-02 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9f79656e4dfa` · [字段定义](../../DATASET.md)*
