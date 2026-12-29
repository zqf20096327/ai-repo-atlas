# SCAU-Computer-Serving-Team/cst-pilot

⭐ 18 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/SCAU-Computer-Serving-Team/cst-pilot) · [官网](https://cst-pilot.cstoa.top/) · 组织维护 · 中文 README

**华南农大计算机维护队的便携式 Windows 现场 AI 诊断工具包**

CST Pilot 是面向计算机维护现场的便携式 Windows 诊断工具，基于 Rust + GPUI 构建，解压到 U 盘免安装运行。以本机后台服务支撑桌面端、内置 TUI 与网页端三界面，内置 16 项只读/受控诊断工具（磁盘检索、传感器、事件日志、只读 PowerShell 等），禁用通用命令执行与文件写入。AI 部分提供多提供商模型接入（26 家以上）、流式会话控制、插队/排队/重试、分支树与上下文压缩，以及离线语音输入加联网模型整理。支持 Ed25519 验签的原位更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定开放 16 项只读与受控工具，禁用通用命令执行与文件写入
- 基于 $MFT 单遍流式快照的整盘检索，首次索引约 0.3～0.6 秒
- 内置 26 家以上模型提供商，支持密钥测试与目录热更新
- 离线语音流式转写，联网时由轻量快模型做标点与术语整理

## 适用场景

- 修机现场用 U 盘免安装诊断 Windows 故障
- 通过对话让 agent 调用只读工具排查系统问题
- 断网环境下进行本地检索与诊断并现场导出报告

## 场景标签

 · 领域:系统运维/诊断工具

## 证据(README 行号)

> L22: **CST Pilot** 是计算机维护队（Computer Service Team，**CST**）打造的便携式 Windows 现场诊断工具，基于自研 Rust + GPUI 核心构建。工具包免安装放入 U 盘即可运行，不必
> L56: - **多提供商与登录**：基于开源项目 pi 的核心架构，内置 26 家以上模型提供商（含 Google Vertex 与自定义网关），支持模型目录热更新、密钥连通性测试及 CSTOA 扫码查看额度。

## 星数曲线

```mermaid
xychart-beta
    title "SCAU-Computer-Serving-Team/cst-pilot 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-29"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-12 18 → 2026-12-29 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1d98a5c5c349` · [字段定义](../../DATASET.md)*
