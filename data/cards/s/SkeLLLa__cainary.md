# SkeLLLa/cainary

⭐ 3 · Rust · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/SkeLLLa/cainary) · [官网](https://skellla.github.io/cainary/) · 个人维护

**离线扫描器：显示 AI 工具与设备监控收集并发送了什么**

用 Rust 编写的只读、离线扫描器，检查本机 AI 工具（Claude Code/Desktop、ChatGPT/Codex、Cursor、GitHub Copilot）及设备监控的遥测与数据去向，绝不联网，仅有一个可选的仅监听 loopback 的 OTel 调试收集器。产品分两部分：macOS 菜单栏应用/Linux 托盘应用，以及同名 CLI（文本或 JSON 输出）。报告按 HIGH/MEDIUM/LOW/OPTED OUT/OK 分级，列出每项发送内容、由谁配置、具体配置文件与键位及厂商文档链接；支持基线对比的变化告警与 OTel 导出载荷预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读本地文件、不联网的隐私扫描，macOS/Linux 双平台
- 按 HIGH/MEDIUM/LOW 等分级列出各 AI 工具发送的内容、配置来源与具体键位
- 基线对比（--since）与变化告警，支持 --json 机读输出
- OTel 导出载荷预览与 cainary explain 逐条解释

## 适用场景

- 安装 AI 编程工具后检查它们本机发送了哪些数据
- 企业设备上确认组织策略与厂商默认遥测的开关状态
- 保存基线并对比后续扫描，发现新出现的数据外发配置

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: cAInary shows what your AI tools and the device monitoring around them track and send, and where it goes. It covers 
> L9: - **The app:** a menu-bar app on macOS and a tray app on Linux. It shows a status icon with the
> L282: Each app and each monitor gets one level:

## 星数曲线

```mermaid
xychart-beta
    title "SkeLLLa/cainary 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `19f68c2ad2db` · [字段定义](../../DATASET.md)*
