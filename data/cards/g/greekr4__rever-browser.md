# greekr4/rever-browser

⭐ 87 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护

**供编码 Agent 驱动的逆向浏览器：记录并映射网页背后 API**

基于 Rust 与 Servo 引擎的 macOS 桌面浏览器，记录标签页发出的每个请求，提供 API Scan 与 Red Team 两种扫描：前者自动驱动站点并绘制 API 地图（非自有站点上改数据请求只记录不发送），后者对已授权主机做安全检查并输出报告。内置聊天可运行 Claude Code 及任何支持 ACP 的 Agent，外部编码 Agent 通过应用内附带的 revb CLI 驱动浏览器，代理可打开页面、读写流量与 Cookie、重放请求。发布包仅限 Apple Silicon macOS，Windows 需源码构建，扫描依赖 PATH 中的 claude。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API Scan 自动驱动站点并生成按主机/路径分组的 API 地图与 HTML 报告
- Repeater 中可编辑并重发请求，扫描结果可导出为 CLI 命令（api.json + rever 二进制）
- revb CLI 供外部编码 Agent 驱动浏览器，支持多 Agent 并行且标签互不干扰
- 安全围栏：改数据请求只记录不发送，登录与文件上传等操作须用户确认

## 适用场景

- 逆向一个站点的前端实际调用了哪些 API 并生成调用客户端
- 调试自己网站的接口与集成问题
- 授权范围内的 API 安全测试并获取 findings 报告

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An agent browser built in Rust, with the Servo engine tuned for reverse engineering web APIs.**
> L18: Rever is a desktop browser that records every request its tabs make. It has two scans.
> L25: Rever's own agent chat runs Claude Code, and Codex or any other agent that speaks ACP (Agent Client Protocol). Codi

## 星数曲线

```mermaid
xychart-beta
    title "greekr4/rever-browser 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 59 --> 89
    line [61, 62, 63, 65, 73, 74, 75, 76, 77, 78, 79, 81, 82, 84, 85, 86, 87]
```

2026-11-25 61 → 2026-12-24 87（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0aa12410c09f` · [字段定义](../../DATASET.md)*
