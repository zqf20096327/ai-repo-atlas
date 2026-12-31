# yj94/JADX-NO-MCP

⭐ 14 · Python · 推送 2026-12-10 · [GitHub](https://github.com/yj94/JADX-NO-MCP) · 个人维护 · 中文 README

**面向安全研究者的 APK 逆向分析工具，输出 AI 可读报告**

桌面与 CLI 形式的 APK 逆向工程辅助工具，整合 JADX/apktool 反编译、Java 调用图导出、native .so 符号与 JNI 分析、加壳检测与安全扫描（权限、URL/IP、危险 API、硬编码密钥）。提供 ASC 按需反编译与 JADX 全量反编译双引擎，缺 ASC 时自动回退。输出 export_for_ai/ 目录下的 ai_context.md、file_index.md 等精简 Markdown 报告，设计目标是供人工审阅或送入 AI 助手分析；--json 模式支持 AI agent 以结构化方式调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- ASC/JADX 双引擎可切换，ASC 缺失时自动回退全量反编译
- 反编译前加壳检测，命中时 GUI 弹窗确认是否继续
- ai_context.md / file_index.md 等 AI 友好精简报告，控制 token 消耗
- --json 输出单条 JSON、有意义退出码与心跳日志，供 AI agent 调用

## 适用场景

- 反编译 APK 并生成可直接交给 AI 助手审阅的分析报告
- 分析大型 APK 时按需定位并反编译目标类，快速分诊
- 扫描 APK 的权限、URL/IP、危险 API 与硬编码密钥
- 导出 JNI/native 符号与调用链报告辅助 native 分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: JADX-NO-MCP is a desktop and CLI helper for APK reverse engineering. It wraps JADX, optional apktool output, Java ca
> L7: The project is designed for security researchers who want a compact export directory that can be reviewed manually o
> L23: - AI-focused output files such as `ai_context.md`, `file_index.md`, and compact security reports

## 星数曲线

```mermaid
xychart-beta
    title "yj94/JADX-NO-MCP 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `554784a4e1ec` · [字段定义](../../DATASET.md)*
