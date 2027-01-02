# myYangyunfan/dsh_desktop

⭐ 790 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/myYangyunfan/dsh_desktop) · [官网](https://github.com/myYangyunfan/dsh_desktop/releases) · 个人维护 · 中文 README

**把 DeepSeek DSH 插件整合成开箱即用的桌面客户端**

DSH Pack 是将官方 @deepseek-ai/dsh 内核与 33 个经过兼容验证的插件打包成一个安装包的 Windows/macOS/Linux 桌面客户端。它内置独立 Node 运行时与 npm CLI，用户无需预装 Node.js，双击启动后由 Tauri 2 壳的 boot 链完成插件同步、补丁与内核预检。功能覆盖插件统一启停/更新、会话地图与归档、Bot 团队群聊、费用余额显示、托盘常驻与桌面通知，并提供安装版/便携版 Full/Lite 三种形态及带 sha256 校验的双源更新链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Node 运行时与 dsh CLI，目标机器无需安装 Node.js/pnpm
- 33 个精选插件随包交付，标注来源仓库、版本与许可证
- Tauri 2 壳带守护瀑布与崩溃自愈：坏插件自动修复、坏配置自动重建
- 客户端级双源更新（GitHub/Gitee）+ sha256 fail-closed 校验

## 适用场景

- 不装 Node.js 也能在桌面直接运行 DSH 及其插件生态
- 统一管理 DSH 插件的安装、启停与更新
- 把 DSH 当长期协作工作台，用 Bot 团队和会话地图管理多会话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **把 DSH 里最好用的一批插件，做成一个开箱即用的桌面客户端。**
> L39: - **完整 dsh，离线可用** — 打包官方 `@deepseek-ai/dsh` 与官方插件全集，断网也能启动。
> L16: > 随包交付完整 dsh 运行时 + 33 个精选伴随插件，架构是 Tauri 2 + 内置 Node：包更小、启动更快，

## 星数曲线

```mermaid
xychart-beta
    title "myYangyunfan/dsh_desktop 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 771 --> 791
    line [774, 773, 772, 774, 776, 773, 774, 773, 776, 777, 779, 777, 776, 777, 789, 790, 790]
```

2026-12-03 774 → 2027-01-02 790（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `30f6201cf3b5` · [字段定义](../../DATASET.md)*
