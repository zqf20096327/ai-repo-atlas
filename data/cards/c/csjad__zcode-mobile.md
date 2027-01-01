# csjad/zcode-mobile

⭐ 4 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/csjad/zcode-mobile) · 个人维护 · 中文 README

**在手机上远程查看和操控电脑端 ZCode 任务的控制台**

由 Android 原生壳（WebView 加载电脑端托管的网页）与电脑端 Python 桥接组成的远程控制工具：桥接以只读方式读取 ZCode 写入本地 SQLite 的会话数据，通过 SSE 增量推送到手机，支持查看任务列表、思考过程、工具调用与待办；指令下发走 ZCode 官方 CLI；定时任务通过向桌面端调度器同构的 SQLite 表写入记录实现增删改；模型切换通过临时改写 provider_config.json 并 15 秒还原实现。连接支持同 WiFi UDP 广播发现、6 位配对码、设备令牌吊销，外网经 Tailscale/隧道中转，默认不经过云端。限制：依赖 ZCode 库表结构、桌面端须保持运行、仅支持 Android 7.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读读取 ZCode 本地 SQLite，SSE 增量推送原始进度
- 6 位配对码 + 每设备独立令牌，可单独吊销
- 定时任务写入调度器同构表实现增删改与立即运行
- 多地址回退：局域网 / Tailscale / 隧道自动切换

## 适用场景

- 出门时在手机上查看电脑端 AI 任务的思考与工具调用进度
- 手机上下发新指令生成接续任务
- 增删改定时任务并切换下发所用模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: 把电脑上的 ZCode 变成手机上的实时控制台：**看任务栏、看每个任务的思考/工具调用/待办，直接下发指令，改定时任务，切换模型**。
> L35: 本项目不做远程桌面、不截屏、不改 ZCode 客户端，而是直接读 ZCode 自己写进本地 SQLite 的会话数据（`session / message / part / todo`），再以 SSE 增量推给手机。**进度是原始
> L52: 3. **下发走官方 CLI**：`zcode.cjs -p "..." --cwd ... --mode yolo`。桥接会在启动时补齐 CLI 需要的 provider 配置和默认模型（改前自动备份）。

## 星数曲线

```mermaid
xychart-beta
    title "csjad/zcode-mobile 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4206bc5267e3` · [字段定义](../../DATASET.md)*
