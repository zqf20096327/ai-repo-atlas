# mrpulor-gh/nuphus

⭐ 113 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/mrpulor-gh/nuphus) · [官网](https://github.com/mrpulor-gh/nuphus) · 个人维护 · 中文 README

**本地优先的个人 AI Agent：真实桌面执行 + 手机遥控**

运行在本机的桌面 AI Agent，用 Rust + Tauri 构建，通过窗口识别、OCR、键鼠控制和内置浏览器操作任意 GUI，无需目标软件提供 API。核心机制包括：Leader 串行编排内部 ExecAgent 并并行调度 Cline、Claude Code 等外部 Agent；把一次 LLM 探索编译为确定性工作流后以极低 token 重复执行。提供 npm 安装、安装包与源码构建三条途径，支持 Windows/macOS/Linux，模型连接由用户自行配置，数据与 OCR/语义搜索引擎全部本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 窗口+OCR+键鼠操控任意 GUI，内置可编程浏览器内核
- LLM 探索一次编译为确定性工作流，零/极低 token 重复执行
- 手机 PWA 经局域网 WebSocket 与桌面共享同一 Agent，可遥控工作流
- 内置 PP-OCRv4 与 Candle 本地引擎，23 个 PDF/图像/视频/音频处理命令

## 适用场景

- 自动化批改试卷、浏览器表单填写等日常桌面操作
- 并行调度多个编码 Agent（Cline、Claude Code）并汇总产出
- 把重复性办公流程固化为可复用的工作流
- 通过手机查看和遥控电脑上正在执行的任务

## 场景标签

`GUI 自动化` `工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L22: **Nuphus 是完全运行在你电脑上的 AI Agent——服务本地、数据私有，拥有真实的桌面执行力，手机是同一局域网内的第二块屏幕。**
> L24: 它识别屏幕、操作鼠标键盘、控制窗口、读写文件、调度浏览器，把 LLM 的推理变成真实的自动化。服务、数据和 Agent 全部运行在本机，模型连接由你自行配置。手机默认通过无线局域网连接桌面，在本地网络内同步同一份记忆、同一个 Ag
> L64: ## 核心亮点

## 星数曲线

```mermaid
xychart-beta
    title "mrpulor-gh/nuphus 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-12", "2026-12-18", "2026-12-21", "2026-12-31"]
    y-axis "stars" 104 --> 114
    line [105, 106, 110, 111, 112, 113]
```

2026-12-02 105 → 2026-12-31 113（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ac1c30151ca3` · [字段定义](../../DATASET.md)*
