# woodti/whisk

⭐ 17 · Swift · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/woodti/whisk) · [官网](https://woodui.com/whisk/) · 个人维护 · 中文 README

**Mac 磁盘清理工具：扫描垃圾文件并给出清理建议**

纯 Swift 编写的 macOS 清理工具，安装包约 3 MB，扫描常规垃圾不到 2 秒。功能覆盖智能扫描（缓存、日志、iPhone 备份、旧安装包）、应用卸载与残留清理、大文件与项目瘦身、空间透镜、定时清理与可撤销的清理记录。AI 说明为可选功能，支持 DeepSeek API、本机 Ollama/LM Studio 或 Apple 智能，AI 只读取文件路径与大小。需 macOS 26+ 与 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 智能扫描：缓存、日志、包管理器缓存、iPhone 备份等一次找全
- 清理默认进废纸篓，清理记录可一键放回
- 可选 AI 说明，支持 DeepSeek、Ollama/LM Studio、Apple 智能
- 提供 whisk 命令行工具与定时清理

## 适用场景

- 定期清理 Mac 上的缓存、旧安装包等垃圾文件
- 卸载应用并清除残留的缓存与配置
- 排查个人目录里的大文件与项目构建产物

## 场景标签

 · 领域:macOS/系统工具

## 证据(README 行号)

> L5:  一个又小又快的 Mac 清理工具。安装包不到 3 MB，2 秒内出结果。
> L126: - 设备支持的话，直接用 Apple 智能

## 星数曲线

```mermaid
xychart-beta
    title "woodti/whisk 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 16, 17, 17]
```

2026-12-18 13 → 2027-01-02 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1ea23a8f1436` · [字段定义](../../DATASET.md)*
