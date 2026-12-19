# Xposed-Modules-Repo/com.niki914.zafiro

⭐ 175 · 推送 2026-12-13 · [GitHub](https://github.com/Xposed-Modules-Repo/com.niki914.zafiro) · 个人维护 · 中文 README

**Android 上的 BYOK 智能体，接管语音助手并跨应用完成任务**

运行在 Android 上的 BYOK Agent：通过 Phone-Use 跨应用操控手机（打开应用、点按滑动、输入文字）替用户执行任务。完整支持 Skills、MCP 与记忆，原生运行 Shell 与 Python 3，自带网络搜索、文件下载、网页阅读工具，可经 SSH 连接远程开发机。借助 LSPosed 接管小布/小爱等语音助手，唤醒后由 Zafiro 回答；不支持接管的设备可使用内置对话界面。动态 Hook 需要 Root；功能与文档位于主仓库 niki914/zafiro。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Phone-Use 跨应用操控手机完成任务
- 支持 Skills、MCP 与记忆，原生运行 Shell 与 Python 3
- 通过 LSPosed 接管小布/小爱语音助手
- 可编写 Xposed 代码并立即生效，SSH 连接远程开发机

## 适用场景

- 用自然语言让 AI 代替操作手机应用
- 唤醒小布/小爱时改由 Zafiro 回答
- 在手机上通过 SSH 操作远程开发机
- 为已安装应用动态编写并生效 Xposed 补丁

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L36: Zafiro 是运行在 Android 上的智能 BYOK Agent。
> L38: 它可以通过 Phone-Use 跨应用操控手机，打开应用、点按滑动、输入文字，替你完成任务。完整支持 Skills、MCP 和记忆，原生运行 Shell 与 Python 3，并自行封装工具实现网络搜索、文件下载和网页阅读。还能通
> L40: 它甚至能为你的 App 编写 Xposed 代码并立即生效。动态 Hook 需要 Root。通过 LSPosed 接管小布助手，唤醒后由 Zafiro 回答。设备不支持接管时，内置对话界面同样可用，Agent 能力完整保留。

## 星数曲线

```mermaid
xychart-beta
    title "Xposed-Modules-Repo/com.niki914.zafiro 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-12-10", "2026-12-15", "2026-12-19"]
    y-axis "stars" 171 --> 176
    line [172, 173, 174, 175, 174, 174]
```

2026-11-20 172 → 2026-12-19 174（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c3732667eb0c` · [字段定义](../../DATASET.md)*
