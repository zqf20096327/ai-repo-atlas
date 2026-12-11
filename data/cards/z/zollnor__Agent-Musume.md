# zollnor/Agent-Musume

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-11-04 · [GitHub](https://github.com/zollnor/Agent-Musume) · [官网](https://github.com/zollnor/Agent-Musume/blob/main/README.md#user-content-%E5%8A%A8%E7%94%BB%E6%BC%94%E7%A4%BA) · 个人维护 · 中文 README

**Windows AI娘桌宠：随本机 AI Agent 工作状态作出反应和互动演出**

基于 Electron 的 Windows 桌宠应用，三位角色分别跟随本机 ChatGPT 桌面版、Codex CLI、Claude Code、DeepSeek Harness 的本地会话，读取会话记录呈现思考、执行工具、等待确认、完成与出错等状态；Agent 间派发子任务、交回结果时以双人互动动画演绎。程序不调用模型、不需要 API Key，全部本机运行。提供 Windows 安装包或 Node.js 源码运行；仅支持 Windows，读取的是工具内部记录格式而非公开接口，远程/WSL/云端会话不触发反应。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地会话记录呈现 Agent 六种工作状态，不调用模型、无需 API Key
- 跨工具任务派发与交接识别（进程父子关系 + 交接 Skill + 统一事件接口）
- 112/112/107 段单人动画及三组双向双人互动动画
- 隐私声明：只读取生命周期、工具类型与时间信息，不上传内容

## 适用场景

- 在使用 Claude Code/Codex 等工具干活时，让桌宠实时反映工作进度
- 演示 Agent 之间的子任务派发与结果交接过程
- 不跑 AI 任务时作为普通桌宠观看日常动作与互动

## 场景标签

 · 领域:桌面工具/开发者工具

## 证据(README 行号)

> L5: AgentMusume 是一款与 AI Agent 会话联动的 AI 娘桌宠。三位角色可分别跟随 ChatGPT/Codex、Claude Code 和 DeepSeek Harness 的本地会话，随思考、工具执行、等待确认和一轮
> L35: - **本机运行**：不额外调用模型，不需要 API Key；没有兼容的 AI 工具也能看日常动作，或从托盘菜单演示互动。
> L37: 桌宠根据 Agent 的状态作出反应；实际 AI 任务由你原来使用的工具执行。

## 星数曲线

```mermaid
xychart-beta
    title "zollnor/Agent-Musume 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `8bceb67ee90e` · [字段定义](../../DATASET.md)*
