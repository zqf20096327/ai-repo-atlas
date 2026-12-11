# Shenchangxin/yoyo

⭐ 32 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Shenchangxin/yoyo) · [官网](https://shenchangxin.github.io/yoyo/) · 个人维护 · 中文 README

**本地桌面 AI agent 工作站：一个窗口接入多个本地 agent**

用 Go 与 Wails v3 编写的开源桌面应用，运行于 Windows/macOS/Linux，将今日待办、任务、技能市场、视频制作、学习与桌面伴侣集成在同一窗口。核心机制：路由器把对话请求转为工单分发给本地 agent（Claude Code、Codex 等支持 ACP 的 14 种），写入与 shell 命令先审批、按 hunk 评审 diff，USD 预算硬停；文件、聊天与密钥保留在本机 vault。模型由用户自备，默认指向 OpenAI 兼容 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个路由器分发工单给 Yoyo 自身或 Claude Code/Codex/Gemini CLI 等 14 种本地 agent（支持 ACP v1）
- 写入与 shell 命令先审批，diff 按 hunk 接受，USD 预算为硬停
- 11 个技能目录市场，安装的技能以 @ 调用，技能包默认关闭
- Create/Shorts/Drama/Canvas 视频制作线，90+ 模型插件

## 适用场景

- 在自己电脑上运行桌面 agent 并查看它的每一步操作
- 给多个本地 agent 分发同一任务并比较结果
- 把日常任务交给本地 agent，聊天不上传云端

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: Yoyo is an open-source super agent for the desktop. It is written in Go with a Wails v3 window and installs on Wind

## 星数曲线

```mermaid
xychart-beta
    title "Shenchangxin/yoyo 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 15 --> 33
    line [16, 20, 21, 22, 24, 26, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-12 16 → 2026-12-11 32（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `49844321db34` · [字段定义](../../DATASET.md)*
