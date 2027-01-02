# Mr-Bingoo/seeu-computeruse

⭐ 52 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Mr-Bingoo/seeu-computeruse) · 个人维护 · 中文 README

**让 AI 客户端在 Mac/Win/Linux 后台操作电脑的 MCP 工具**

SeeU 通过代理光标与后台窗口读写，让 Claude、Codex、Cursor 等 AI 客户端在三大系统上后台看画面、点击、打字、滚动，不抢占用户的鼠标与前台窗口。每个动作会检查画面变化，未生效时换方式或停下报告。提供四种安装途径：把仓库链接发给 AI 自动接入、Claude Code/Codex 插件、uvx/MCP 配置、以及源码 pip+git clone 自装。Mac 需开辅助功能与录屏授权；Linux 仅支持 GNOME 45+ 桌面，需装 GNOME 小插件并注销重登。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理光标与后台标签页操作，不抢鼠标、不切前台窗口
- 动作逐步检查画面变化，未生效则换方式或停下报告
- 四种安装方式：AI 自动接入、插件、uvx MCP、源码
- 收录进 GitHub MCP Registry，支持 20 余种 AI 客户端

## 适用场景

- 让 AI 在备忘录/记事本里后台记待办、整理桌面文件
- 让 AI 在后台浏览器里读网页、填表、点按钮
- Mac 上通过 iPhone 镜像后台操作手机 App 签到
- VS Code 里让 AI 盯着测试用例跑到出结果

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: 它会在屏幕上再放一个代理鼠标替 AI 干活，多个任务同时跑就有多个，颜色各不相同。看画面、点击、输入、滚动都在后台完成，不抢你的鼠标、不切你的前台窗口。你可以照常写文档、回消息，它会在旁边做它的事，点击 SeeU 悬浮标就可以知道
> L121: 先装好 uv，再在 AI 客户端的 MCP 设置里加一个本机(STDIO)服务就行，不用下载 SeeU，也不用跑接入命令 :
> L226:  DeepSeek Harness 客户端(下载安装的 App)、Kimi Code、智谱 ZCode、MiniMax Code，以及其他支持 MCP 的 把「首选方式」那句发给它，它会把 SeeU 加进自己的 MCP 设置；也

## 星数曲线

```mermaid
xychart-beta
    title "Mr-Bingoo/seeu-computeruse 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 55
    line [13, 14, 15, 16, 17, 20, 43, 52, 52]
```

2026-12-03 13 → 2027-01-02 52（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a20215334445` · [字段定义](../../DATASET.md)*
