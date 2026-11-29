# greekr4/rever-browser

⭐ 62 · Rust · MIT · 推送 2026-11-27 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护

**AI agent 驱动的 API 逆向工程浏览器工作台**

Rust 编写的桌面应用（GPUI 外壳嵌入 Servo 引擎），将真实浏览器标签页与本地 claude CLI agent 配对：内建网络抓取记录每个请求，agent 分析站点 JS/WASM、通过 178 个工具驱动标签页，完成捕获→分析→重放→验证→自动化的五阶段逆向流程，最终导出确定性宏、CLI 命令或 Python 客户端。含 Red Team 模式：自动注册登录、并行扫描多标签页并输出 OWASP 风格报告，在非自有目标上拦截改状态的请求。目前仅能从源码构建，无安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内嵌 Servo 引擎网络抓取，agent 可读取全部流量（含 WebSocket 帧）
- 178 个工具覆盖流量捕获、JS 反混淆、WASM 反编译、加密钩子、重放 fuzz、安全审计
- 宏/工作流以无 LLM 参与的确定性方式重放，可导出 CLI 命令与 Python 客户端
- Red Team 模式带 capture-not-send 网络围栏与 OWASP 类别清单

## 适用场景

- 分析目标网站的请求签名逻辑并生成可复现的 API 调用
- 对自有或实验环境执行自动化安全探测并输出发现报告
- 反混淆站点 JS 与反编译 WASM 模块定位签名代码

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L16: `rever-browser` is a desktop app built in **Rust** (a GPUI shell around the Servo engine) that pairs a **real brows
> L30: |**Automate**|Freeze the working sequence into a deterministic macro, a CLI command, or a Python client, with no LL

## 星数曲线

```mermaid
xychart-beta
    title "greekr4/rever-browser 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29"]
    y-axis "stars" 44 --> 63
    line [46, 48, 49, 48, 45, 53, 55, 56, 60, 61, 62, 62]
```

2026-10-27 46 → 2026-11-29 62（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `c5e9204ec363` · [字段定义](../../DATASET.md)*
