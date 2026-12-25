# SCAU-Computer-Serving-Team/cst-pilot

⭐ 18 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/SCAU-Computer-Serving-Team/cst-pilot) · [官网](https://cst-pilot.cstoa.top/) · 组织维护 · 中文 README

**计算机维护队的便携式 Windows 现场诊断 Agent 工具**

面向计算机维护队队员的便携式 Windows 诊断工具，基于 Rust Pi 核心构建，即插即用、不向机主系统安装运行环境或驱动。功能覆盖只读软硬件诊断（负载、进程、GPU、传感器、事件日志、$MFT 磁盘扫描与全盘文件检索）、按风险分档生成修复命令清单、BitLocker 受控操作、GPUI 桌面/TUI/Web 三端工作台，以及经双重 Ed25519 验签的原位升级与异常回滚。遥测默认启用，采用 MIT 许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读诊断覆盖硬件传感、事件日志、$MFT 磁盘扫描与全盘文件检索
- 按风险分档生成 .txt 修复命令清单并一键打开
- GPUI 桌面、内置 TUI 与本机 Web 三端共享后台服务
- 双重 Ed25519 验签原位升级，异常自动回滚

## 适用场景

- 现场接机时在机主电脑上免安装做软硬件诊断
- 按风险分档生成修复命令清单交队员手动执行
- 查询 BitLocker 状态并进行受控解锁/解密操作

## 场景标签

 · 领域:系统工具/运维诊断

## 证据(README 行号)

> L20: **CST Pilot** 是计算机维护队（Computer Service Team，**CST**）的便携式 Windows 现场诊断工具，基于自研 Rust Pi 核心构建，在机主电脑上即插即用，不向系统安装运行环境或驱动。
> L50: |`app/`|随发行包只读分发的运行期提示词、诊断技能、默认模板与遥测配置|
> L24: 1. **只读软硬件诊断**：覆盖整机负载、进程与 GPU 占用、硬件传感、开机自启、Windows 事件日志、设备与驱动，以及纯 Rust `$MFT` / Win32 并行磁盘扫描与全电脑文件检索。

## 星数曲线

```mermaid
xychart-beta
    title "SCAU-Computer-Serving-Team/cst-pilot 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-12 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `38f8efbbc595` · [字段定义](../../DATASET.md)*
