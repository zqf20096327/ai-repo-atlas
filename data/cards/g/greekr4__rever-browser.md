# greekr4/rever-browser

⭐ 82 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护

**供开发者配合编码 agent 做网页 API 逆向的 Rust 桌面浏览器**

用 Rust 编写的桌面浏览器，GPUI 窗口承载 Servo 引擎，2026 年 11 月起替代原 Electron 版本。用户在普通标签页浏览网站，agent 在同一标签页内对请求进行操作：网络层记录全部请求与 WebSocket 消息，提供 API Map 列举和比较端点、JS 反混淆与 WASM 反编译、带原 cookie/TLS 的请求重放编辑、宏录制与 Python/CLI 导出、Red Team 模式生成 findings 报告。仅支持 macOS Apple Silicon，需在 PATH 中安装 Claude Code，反混淆需另装 webcrack。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一共享浏览器，用户可实时看到 agent 在真实标签页中的每步操作
- 引擎网络层记录全部请求与 WebSocket 消息，生成 API Map
- 搜索并反混淆 JS bundle、恢复 source map、反编译 WASM、Hook Web Crypto 捕获密钥
- 请求重放编辑、宏录制，可导出为 CLI 命令或 Python 代码

## 适用场景

- 调试和逆向网站调用的 API 端点
- 授权范围内的安全研究与红队测试
- 录制可复用的 API 调用流程并导出为脚本
- 从已登录浏览器导入会话后分析需要鉴权的接口

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L16: rever is a desktop browser written in Rust. A GPUI window hosts the Servo engine. You browse a site in a normal tab
> L33: The built-in agent needs `claude` (Claude Code) on your PATH. Install `webcrack` if you want JavaScript deobfuscati

## 星数曲线

```mermaid
xychart-beta
    title "greekr4/rever-browser 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 53 --> 84
    line [55, 56, 60, 61, 62, 63, 65, 73, 74, 75, 76, 77, 78, 79, 81, 82]
```

2026-11-19 55 → 2026-12-18 82（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `885cee3353ca` · [字段定义](../../DATASET.md)*
