# krispuckett/halfwild

⭐ 36 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/krispuckett/halfwild) · [官网](https://www.krispuckett.com/halfwild) · 个人维护

**把自选 coding agent 接入 iOS 应用的自托管客户端**

Halfwild 是一个开源 iOS 应用（SwiftUI），配合运行在用户 Mac 上的 agent（如 Claude Code、Codex、Gemini key 或本地模型）使用：以线程形式与 agent 对话，保存提醒与待办列表、规划日程、查看照片、免提交谈，并通过 Dynamic Island 像素动物与锁屏卡片展示 agent 工作状态。依赖 Tailscale 实现手机到 Mac 的远程连接。安装通过终端脚本下载仓库到 ~/halfwild 运行，需 Xcode 与 macOS/iOS 特定版本；作者声明不提供支持，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将用户自选的 agent（Claude Code/Codex/Gemini key/本地模型）接入 iOS 应用
- 线程式对话管理提醒、待办、日程规划与照片查看
- Dynamic Island 像素动物与锁屏卡片展示 agent 状态
- 通过 Tailscale 从任意位置连接 Mac 上的 agent

## 适用场景

- 在 iPhone 上随时与运行在自己 Mac 上的 agent 对话
- 用 agent 记录提醒和待办、规划一天
- 免提语音与 agent 交流并接收完成通知

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: Halfwild is open source, and it lets you connect the agent of your choice to a beautiful iOS app.
> L14: You talk to your agent in threads, one for each thing you’re working on. Tell it your reminders, your to-dos, anyth
> L37: - **An agent.** Claude Code with a Claude plan, Codex with a ChatGPT plan, a Gemini key, a model on your Mac, or an

## 星数曲线

```mermaid
xychart-beta
    title "krispuckett/halfwild 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 35
    line [20, 29, 30, 34, 34]
```

2026-12-28 20 → 2027-01-02 34（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1e18e0c5ec23` · [字段定义](../../DATASET.md)*
