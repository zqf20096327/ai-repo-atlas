# greekr4/rever-browser

⭐ 100 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护 · 中文 README

**面向逆向工程的 agent 浏览器：让编码 agent 读取网页背后的 API 调用**

用 Rust 与 Servo 引擎构建的 macOS 桌面浏览器，记录标签页发出的每个请求，提供 API Scan 与 Red Team 两种扫描：前者驱动站点并绘制 API 地图，输出 HTML 报告与 CLI/OpenAPI 3.1 导出；后者在仅限回环/实验室主机的限制下检测安全问题并生成报告。内置聊天运行 Claude Code 及任何支持 ACP 的 agent，外部 agent 通过 revb CLI 打开页面、读取流量、发送/重放请求。写方法请求默认只记录不发送，登录、上传等操作由用户确认。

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

- API Scan 映射含点击/输入触发的 API，导出为 CLI 与 OpenAPI 3.1
- Red Team 扫描仅对回环与实验室主机执行，发现项可复制为修复任务
- 支持 Claude Code 与任意 ACP agent，多 agent 并行且标签页隔离
- HAR 文件可一键转换为同格式 CLI，diff/check 检测 API 变化

## 适用场景

- 逆向分析站点搜索框、翻译等功能实际调用的 API
- 为已捕获的 API 生成可复用客户端并监控其行为变化
- 在自有或授权主机上做 API 安全测试

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An agent browser built in Rust, with the Servo engine tuned for reverse engineering web APIs.**
> L18: Rever is a desktop browser that records every request its tabs make. It has two scans.
> L25: Rever's own agent chat runs Claude Code, and Codex or any other agent that speaks ACP (Agent Client Protocol). Codi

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `54883be4586f` · [字段定义](../../DATASET.md)*
