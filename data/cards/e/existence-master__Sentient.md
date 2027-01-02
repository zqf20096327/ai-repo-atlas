# existence-master/Sentient

⭐ 766 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/existence-master/Sentient) · [官网](https://existence.technology/sentient) · 组织维护

**本地运行的个人 AI 助手：长任务、记忆、语音与设备**

运行在用户自己电脑上的个人 AI 助手：以自然语言描述任务，由应用规划并执行一次性、定时或触发式长任务，失败可断点重试；内置可修正的用户画像记忆并每晚自动合并整理；支持语音唤醒、Telegram 消息、手机与智能眼镜配对。模型可任意选择本地或云端（本地推荐 Ollama），无需账号，数据存于单一 SQLite 文件。提供 Windows/macOS/Linux 安装包，也可用 Python 3.12 + uv + Node 22 从源码运行。v3 处于 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 长任务编排：定时/触发/并行 helper，实时日志与断点重试
- 本地语音识别，语音包一次下载
- 夜间记忆整理：合并重复、解决矛盾、写变更日志
- 支持 Gmail、Slack、Home Assistant 及任意 MCP server

## 适用场景

- 让助手定时盯价格或邮件变化并主动通知我
- 本地模型下处理私人任务，数据不出电脑
- 配对手机或智能眼镜随身使用语音助手
- 整合 Gmail、日历、GitHub 等工具的自动化

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Your personal assistant, running on your own computer.
> L4:  It runs long tasks for you, remembers what matters, notices things before you ask, and talks with you by voice.
> L128: The desktop app starts a local Python engine. One agent loop powers chat, tasks, helpers, proactivity and voice, a

## 星数曲线

```mermaid
xychart-beta
    title "existence-master/Sentient 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 733 --> 769
    line [736, 738, 739, 740, 742, 744, 746, 748, 749, 756, 757, 759, 760, 764, 765, 766, 766]
```

2026-12-04 736 → 2027-01-02 766（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fb71e5f37033` · [字段定义](../../DATASET.md)*
