# Hash-7777/HashGentic-CLI

⭐ 21 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Hash-7777/HashGentic-CLI) · [官网](https://hashcortx.com) · 个人维护

**Rust 终端编码 Agent：本地/云模型下审查补丁并运行测试**

单一编译可执行文件的终端编码 Agent，以 Rust 编写。核心流程：在聊天中指定文件或文件夹授权访问，Agent 生成建议 diff 供人工审查后应用，可开启「Prove with tests」在相关编辑后自动运行项目测试；支持清单跟踪（/tracker）、消息队列、Ctrl+S 中途改向、/undo 回滚。模型可选本地或云提供商，本地模型可离线工作。另含 Skills（SKILL.md 开放格式）、基于 Chromium 的动效导出（GIF/PNG，视频需 FFmpeg）、四语言离线语音旁白（48 kHz WAV）。项目沙箱依赖 macOS sandbox/Linux bubblewrap/Windows AppContainer。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手动模式下先审查 diff 再接受编辑，测试相关编辑后自动运行项目检查
- 支持本地模型离线使用，云提供商仅接收发送给它的上下文
- SKILL.md 开放格式的 Skills 机制（skills/ 或 .agents/skills/ 目录）
- 内置四个离线语音（美/英英语、西班牙语、意大利语），输出 48 kHz 24-bit WAV

## 适用场景

- 在终端里让 Agent 复现 bug、写测试、给出补丁并跑测试
- 用本地模型离线处理私有代码库
- 为发布生成动效影片与旁白配音
- 通过 SKILL.md 固化团队的代码风格指南

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Review the patch and run your tests in one terminal. Choose a local model or a cloud provider.**
> L53: Run `hashgentic` for chat or `hashgentic -C .` in a project folder. Choose a model with `/model`. A cloud provider 
> L70: Review the proposed diff before accepting an edit in manual mode. With **Prove with tests** enabled, HashGentic run

## 星数曲线

```mermaid
xychart-beta
    title "Hash-7777/HashGentic-CLI 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-29"]
    y-axis "stars" 5 --> 22
    line [6, 7, 9, 17, 20, 21, 21]
```

2026-12-17 6 → 2026-12-29 21（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ce00e152b77d` · [字段定义](../../DATASET.md)*
