# chenshaorong0118/apple-hid-agent

⭐ 62 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/chenshaorong0118/apple-hid-agent) · 个人维护 · 中文 README

**无 jailbreak iPhone/iPad 的硬件 AI 代理，单 ESP32-S3 触控输入**

基于一块约 $4 的 ESP32-S3 与 Linux 主机，通过 BLE HID 实现 5 指绝对触控（0x0D）与 UTF-16LE 原生 Unicode 输入（0x10），对未越狱的 iPhone/iPad 执行免 App 的自动化操作。视觉侧经 AirPlay（UxPlay+GStreamer）取本地 30fps 画面，配合 Gemini Live 或 OpenAI+本地 OCR 驱动操作决策；可选 Classic BT HFP 通话与 MCP/Web KVM 接入。安装走 install.sh 脚本，Manual Web KVM 与 MCP 不需模型 API key；完整端到端验证仅限 Linux 主机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 0x0D 5 指绝对触控与 0x10 UTF-16LE 输入，零剪贴板改动
- AirPlay 镜像 + 本地 30fps 画面检测（MAD≥12 门控）
- 可选 Classic BT HFP 通话（PipeWire 隔离上下行音频）
- MCP stdio 与 Web KVM 接入，无需模型 API key 即可手动操控

## 适用场景

- 在未越狱 iPhone/iPad 上让 AI 代理代为完成设置导航、文本输入等操作
- 免越狱自动化多语言与 emoji 文本输入测试
- 通过蓝牙 HFP 搭建 AI 免提通话流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Zero-app hardware AI agent for unjailbroken iPhone &amp; iPad · AirPlay + Gemini Live + MCP / Web KVM
> L35: |**Vision**|Screenshots or UI snapshots via the driver|Requires a separate capture source|**Local 30 fps settle & p
> L99: - **Gemini Live (recommended)**. Set `VISION_BACKEND=live` and `GEMINI_API_KEY` in Quick Setup. Try `uv run --no-sy


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `029bf27d9733` · [字段定义](../../DATASET.md)*
