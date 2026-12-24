# jiiim/ds-menu-bar

⭐ 20 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jiiim/ds-menu-bar) · 个人维护

**管理本机 ds4-server 进程的 macOS 菜单栏控制面板**

面向已有 DwarfStar 本地部署的 Mac 用户：在菜单栏启动/停止/监控单个 ds4-server 进程，展示状态、进程 ID 与可选的 prefill/生成吞吐显示。提供七个设置面板覆盖模型路径、服务端口、上下文与性能参数、KV cache 磁盘检查点、MTP 投机解码与日志/请求追踪。自身不下载或编译 ds4-server 与模型文件，要求用户自备可执行文件与 DwarfStar 专用 GGUF；崩溃时默认自动重启一次。支持 Homebrew cask 与 DMG 安装，需 Apple silicon 与 macOS 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 菜单栏启停与监控单个 ds4-server 进程，显示状态与吞吐
- 模型感知设置：识别 DwarfStar GGUF 家族并校验文件
- KV cache 磁盘检查点与 MTP 投机解码配置
- 崩溃检测与一次性自动重启，轮转日志与可选请求追踪

## 适用场景

- 在 Mac 菜单栏管理本地 ds4-server，不开终端窗口
- 切换不同 ds4-server 构建或模型文件而无需重新下载
- 为本地端点配置端口、上下文、KV cache 等服务参数
- 服务器崩溃后自动重启并接收通知

## 场景标签

 · 领域:本地 LLM 运行管理工具

## 证据(README 行号)

> L5: DS Menu Bar is a native macOS control surface for your existing
> L7: configures, and monitors one local `ds4-server` process without keeping a
> L37: - Starts, stops, and monitors `ds4-server` from

## 星数曲线

```mermaid
xychart-beta
    title "jiiim/ds-menu-bar 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-22", "2026-12-24"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-25 18 → 2026-12-24 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `07330cda94f3` · [字段定义](../../DATASET.md)*
