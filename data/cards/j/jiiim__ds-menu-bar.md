# jiiim/ds-menu-bar

⭐ 20 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jiiim/ds-menu-bar) · 个人维护

**管理本地 ds4-server 进程的 macOS 菜单栏控制面板**

面向已自建 DwarfStar 环境的 Mac 用户：在菜单栏启动、停止、配置与监控单个本地 ds4-server 进程，显示生成吞吐与服务状态，并按检测到的模型家族生成可预览的启动命令。应用不下载、构建或更新服务器与模型文件，仅管理自身启动的进程，不支持远程/分布式/CUDA/ROCm 服务器。提供 Homebrew cask 与签名公证的 DMG 两种安装方式，也可用 make 从源码构建。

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

- 菜单栏启停与监控 ds4-server，展示 prefill/生成吞吐
- 检测 DwarfStar GGUF 模型家族并校验文件后启动
- 七面板设置：性能、KV cache 磁盘检查点、MTP 推测解码等
- 崩溃自动重启一次、旋转日志与可选请求 trace

## 适用场景

- 不想常开终端窗口地启停本地 ds4-server
- 自选可执行文件与 GGUF 模型并保留自定义目录结构
- 在菜单栏查看本地 LLM 服务的吞吐与状态
- 用系统自带的 Console 查看服务器日志与诊断 trace

## 场景标签

 · 领域:本地 LLM 运行/桌面工具

## 证据(README 行号)

> L5: DS Menu Bar is a native macOS control surface for your existing DwarfStar setup. It starts, stops, configures, and m
> L7: DS Menu Bar manages a single `ds4-server` process on your Mac where the app is running. It does not manage remote, d
> L21: - Use the resulting local endpoint with any client that speaks one of the HTTP APIs `ds4-server` serves: OpenAI, Re

## 星数曲线

```mermaid
xychart-beta
    title "jiiim/ds-menu-bar 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-22", "2026-12-25"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-26 18 → 2026-12-25 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fbc6e422a215` · [字段定义](../../DATASET.md)*
