# aw-121-wa/openmv-lite

⭐ 4 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/aw-121-wa/openmv-lite) · 个人维护 · 中文 README

**AI 代理可经 MCP 控制的 OpenMV 相机调试客户端**

纯 Rust 编写的 Windows 单文件（约 7 MB）桌面客户端，配合 OpenMV 相机做现场调试：实现 Protocol V2 与 v4.x USBDBG 回退、PC 端 find_blobs() 模拟、Auto LAB 阈值整定、240 帧回放、AVI 录制、串口绘图与免跳线 DFU 刷机。内建 MCP 服务器（21 个工具，Streamable HTTP 与 stdio）及 43 个本地 HTTP 端点，供 AI 代理读取画面、调整 LAB、运行与部署脚本；也可脱离 AI 作为常规调试工具使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个原生 MCP 工具，返回 live 帧、掩膜与 blob 叠加图（image/jpeg）
- PC 端 find_blobs() 模拟与交互式 Auto LAB 阈值整定，Insert to Code 同步代码
- 240 帧时间机器回放并联动毫秒级日志；免跳线 DFU 固件更新
- 单文件可执行，静态链接 CRT，无需 Qt/Python/OpenCV/FFmpeg

## 适用场景

- 机器人比赛现场快速调试 OpenMV 视觉阈值
- 让 AI 代理通过 MCP 连接相机，自动整定 LAB 并部署脚本
- 复现偶发视觉漏检：回放 240 帧 + 按日志模式触发抓帧
- 多相机并行调试（--http-port 指定不同端口）

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: Designed as a fast field-debugging companion alongside the official OpenMV IDE, **OpenMV Lite** focuses on **AI-ass
> L38: ## Native MCP Server (21 Tools for AI Agents)

## 星数曲线

```mermaid
xychart-beta
    title "aw-121-wa/openmv-lite 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `00a1279fdb5e` · [字段定义](../../DATASET.md)*
