# greekr4/rever-browser

⭐ 100 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护 · 中文 README

**面向逆向工程的 agent 浏览器：让编码 agent 读取网页背后的 API**

用 Rust 与 Servo 引擎构建的 macOS 桌面浏览器，记录标签页发出的每个请求。提供 API Scan（驱动站点并绘制 API 地图，非自有站点上默认拦截写类请求）与 Red Team（对自有主机做安全检查并生成报告）两种扫描；扫描由 Claude Code worker 执行。内置 agent 聊天运行 Claude Code 与 ACP 协议 agent，外部 agent 通过内置 CLI `revb` 驱动浏览器。报告可导出为 CLI 与 OpenAPI 3.1。发布版仅限 macOS（Apple Silicon），Windows 需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录页面全部请求并生成按主机/路径分组的 API Map
- 扫描报告可导出为可执行 CLI 与 OpenAPI 3.1 文件
- 支持 Claude Code 与任何 ACP 协议 agent，外部 agent 经 revb 驱动
- 内置安全围栏：非自有站点拦截写请求，登录/上传等操作需用户确认

## 适用场景

- 逆向分析站点搜索、翻译等功能的底层 API 调用
- 把抓包得到的 HAR 文件一键导出为可调用的 CLI
- 授权安全研究中的 API 探测与漏洞检查
- 让编码 agent 代为操作浏览器并基于抓到的 API 写客户端

## 场景标签

`浏览器自动化` `网页抓取` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L25: Rever's own agent chat runs Claude Code, and Codex or any other agent that speaks ACP (Agent Client Protocol). Codi
> L18: Rever is a desktop browser that records every request its tabs make. It has two scans.

## 星数曲线

```mermaid
xychart-beta
    title "greekr4/rever-browser 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 62 --> 100
    line [65, 73, 74, 75, 76, 77, 78, 79, 81, 82, 84, 85, 86, 87, 88, 91, 96, 97, 97]
```

2026-12-04 65 → 2027-01-02 97（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b7ba538a3311` · [字段定义](../../DATASET.md)*
