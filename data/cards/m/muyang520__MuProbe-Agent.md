# muyang520/MuProbe-Agent

⭐ 322 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/muyang520/MuProbe-Agent) · [官网](https://muprobe.com) · 个人维护 · 中文 README

**跨平台移动端安全研究与协议分析桌面工作台**

基于 Rust + Tauri v2 + Go + C/SDL2 构建的桌面端应用，将 Android/iOS 真机同屏操控、全协议抓包拦截（HTTP/HTTPS MITM/WebSocket/gRPC/SOCKS5）、内置 JS 逆向浏览器、85 种算子的编解码沙箱整合为单一原生应用，配置与会话存于本地 SQLite。AI 相关部分为多 Agent 配置中枢：统一管理 22 款命令行与桌面 AI 客户端，支持供应源池复用、四协议 SSE 收流与 MCP 工具总线；仓库另以 MIT 开源 10 套移动端逆向 SKILL.md 及配套 Python/Frida 脚本，可安装到外部 AI 工具。提供三平台安装脚本与手动安装包。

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

- 60FPS Android/iOS 真机同屏操控与 iOS 工具箱（越狱矩阵、IPA 签名、免 Frida 砸壳）
- 全协议抓包引擎 MuProxy（9 合 1 规则引擎、20 种载荷视图、CA 热导入）
- 22 款 AI 客户端统一配置中枢，支持四协议收流与 :18099/mcp 工具总线
- 开源 10 套移动端逆向 SKILL.md 及配套脚本，可同步至外部 AI 客户端

## 适用场景

- 对 Android/iOS 应用做授权范围内的安全审计与协议分析
- 抓包拦截与改包排查 Flutter 等跨端框架的网络问题
- 统一管理本机多款 AI 命令行客户端的模型供应源
- 在逆向分析中借助 AI 客户端运行技能脚本辅助初筛

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  跨平台移动端安全研究与协议分析工作台，集成 Android / iOS 真机同屏、全协议抓包拦截、内置 JS 逆向浏览器与多 Agent 协同中枢。
> L26: **MuProbe Agent** 基于 `Rust + Tauri v2 + Go + C/SDL2` 构建，将真机控制、网络抓包、Web 逆向、编解码沙箱与本地 AI 客户端管理整合进单一原生桌面端，全量配置与会话存储于本地 
> L36: |**多 Agent 配置中枢与协同工作台**|统一管理 Claude Code、Codex、Antigravity CLI (`agy`)、DeepSeek Harness (`dsh`，含 `$DSH_HOME/profile

## 星数曲线

```mermaid
xychart-beta
    title "muyang520/MuProbe-Agent 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 353
    line [9, 164, 208, 233, 280, 305, 322, 322]
```

2026-12-25 9 → 2027-01-02 322（+313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d410d72eccec` · [字段定义](../../DATASET.md)*
