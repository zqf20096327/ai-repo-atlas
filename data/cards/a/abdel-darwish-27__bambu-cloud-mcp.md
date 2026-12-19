# abdel-darwish-27/bambu-cloud-mcp

⭐ 50 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/abdel-darwish-27/bambu-cloud-mcp) · 个人维护

**MCP 服务器：让 AI 助手搜索、切片并打印 Bambu 云模式打印机**

面向 Bambu Lab 打印机用户的 MCP 服务器，保持打印机处于云模式以继续使用 Bambu Handy。提供 MakerWorld 模型搜索与下载、按用户 Bambu Studio 预设切片、悬空检查与板材预览、AMS 料盘检查与多色映射、打印前确认与打印控制、摄像头快照与床面检查等工具。运行依赖 Node.js 18+、Bambu Studio、make/g++、ffmpeg 及 Python 3 与 Pillow；通过 git clone 后 npm 构建安装。打印仅在切片并预览后放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MakerWorld 搜索/下载 + 按 Bambu Studio 预设切片
- AMS 全料盘读取与多色映射，preflight 打印前校验
- 云模式下摄像头快照与床面检查（libBambuSource 读取直播帧）
- print_file 仅接受一次有效的 preview_id，防止未预览打印

## 适用场景

- 在 Claude 等助手对话里搜索模型并直接发送到 Bambu 打印机
- 打印前让助手检查悬空、板材预览与 AMS 料盘匹配
- 多色打印时由助手完成料盘到 AMS 托盘的映射
- 通过助手查看打印进度与腔体快照

## 场景标签

 · 领域:3D 打印/工具

## 证据(README 行号)

> L1: Bambu Cloud MCP. Print with your assistant. Keep Bambu Handy.
> L8: Find a model on MakerWorld, check how it will print, slice it with your Bambu Studio presets, and send it from your 

## 星数曲线

```mermaid
xychart-beta
    title "abdel-darwish-27/bambu-cloud-mcp 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 44 --> 51
    line [45, 50]
```

2026-12-18 45 → 2026-12-19 50（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f2fd09c4d5d1` · [字段定义](../../DATASET.md)*
