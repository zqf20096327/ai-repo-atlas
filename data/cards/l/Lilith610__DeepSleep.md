# Lilith610/DeepSleep

⭐ 4 · HTML · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Lilith610/DeepSleep) · 个人维护 · 中文 README

**本地优先的移动端 DeepSeek 对话迁移与续聊客户端**

运行在浏览器/Android WebView 中的 DeepSeek 客户端，核心功能：导入官方导出的对话 ZIP 并在本机解析续聊、提供聊天与工作两种模式，工作模式下模型通过 run_shell/read_file 工具与最多 5 轮的 Agent 循环在本机执行命令，执行通道按 root→Shizuku→su→应用权限逐级降级。附带无障碍读屏操控（screen_read/click/input/swipe/key 五个工具）、Canvas 长图分享、音乐播放器与三语界面。数据全部存于本机 localStorage/IndexedDB。浏览器可用全部对话功能，shell/TTS/通知栏需 Android 壳。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导入 DeepSeek 官方 ZIP 对话记录，本地解析不上传
- 前端 Agent 循环：解析 tool_calls→本机执行→结果回灌，最多 5 轮
- 无障碍读屏+操控：5 个 screen_* 工具，每步读屏确认
- shell 通道三级降级（root/Shizuku/应用权限），结果标注真实通道

## 适用场景

- 把 DeepSeek 官方导出的历史对话搬到手机本机继续聊
- 在手机上通过自然语言让 AI 执行 shell 命令与跨应用自动化操作
- 离线保存与全文搜索个人对话记录，数据不出本机

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L23: DeepSleep 是一个跑在浏览器 / Android WebView 里的 DeepSeek 客户端。核心解决三件事：
> L54: - 模型可调用工具：`run_shell`（执行命令，分别捕获 stdout/stderr）、`read_file`

## 星数曲线

```mermaid
xychart-beta
    title "Lilith610/DeepSleep 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 4, 4]
```

2026-12-14 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `b60eae6b733e` · [字段定义](../../DATASET.md)*
