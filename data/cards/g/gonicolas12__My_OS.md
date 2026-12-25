# gonicolas12/My_OS

⭐ 11 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gonicolas12/My_OS) · [官网](https://github.com/gonicolas12/My_OS/releases/latest) · 个人维护

**Arch 系 AI 发行版：快捷键唤起本地助手以自然语言操作电脑**

基于 Arch Linux 的发行版（含 Xfce/X11 live ISO），内建随系统的 AI 助手：全局快捷键弹出 Qt/PySide6 窗口，可自然语言完成文件整理、pacman 软件包安装、亮度/音量等系统设置、进程管理与屏幕自动化（经辅助树+OCR 描述屏幕后模拟点击输入）。默认本地运行 Qwen（经 Ollama），可按请求手动启用 Claude 云端。所有操作经 4 级风险权限引擎，敏感操作默认拒绝、需显式确认，polkit 一次性提权，SQLite 记录审计日志。文档（法语）要求 ≥12GB 内存运行本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：Qwen 经 Ollama 100% 在机运行，云端 Claude 按请求 opt-in
- 4 级风险权限引擎：敏感操作默认 Deny，删除仅允许一次性确认，SQLite 全量审计
- 屏幕自动化：无视觉模型，通过辅助树与 OCR 编号元素后操作鼠标键盘，边缘发光提示与 Esc/■ 停止
- 英文/法文双语，ISO 修复了早期版本继承的 SSH 服务端漏洞（v1.0–v1.10）

## 适用场景

- 用自然语言整理下载文件夹、安装软件、调节系统设置
- 让本地模型代为填写网页表单等图形界面操作
- 在数据不出本机的前提下使用桌面 AI 助手

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L14: > A Linux distribution (Arch-based) with an AI built *into the core of the system*. A
> L103: - **Local by default** — the Qwen model runs on the machine via Ollama. No data leaves
> L109: - **Safe by design** — every action is classified by risk; sensitive actions ask for

## 星数曲线

```mermaid
xychart-beta
    title "gonicolas12/My_OS 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2fd1628b9c70` · [字段定义](../../DATASET.md)*
