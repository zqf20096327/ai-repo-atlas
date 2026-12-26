# Experimental-Microscopy-Lab/ScopeOne

⭐ 10 · C++ · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/Experimental-Microscopy-Lab/ScopeOne) · 组织维护

**面向显微成像社区的 C++/Qt 显微镜控制平台**

基于 C++ 与 Qt 的开源显微镜控制平台，兼容 Micro-Manager 设备生态：加载 .cfg 配置与设备适配器，提供多相机实时成像、OpenGL 查看器、GPU 在线图像处理、ONNX 深度学习推理（如 DnCNN 去噪）与 OME 格式多维采集记录。提供 Windows 预构建安装包，Linux/macOS 可源码构建；支持 headless 模式、Python 外部进程集成（PyPI 客户端）与 MCP 服务器供 AI agent 控制，Core 层统一执行硬件安全范围与操作日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 Micro-Manager 设备适配器，可直接加载 .cfg 与多相机配置
- GPU 加速在线处理与 ONNX 模型实时推理（演示 DnCNN 约 150 FPS）
- Local API + ScopeOneMcpServer 支持 MCP 兼容 AI agent 检查与控制
- headless 模式与 Python 客户端支持自动化多维采集

## 适用场景

- 在没有专有控制软件的硬件上搭建显微镜采集流程
- 用 Python/Jupyter 环境驱动硬件控制与多维实验
- 让 AI agent 通过 MCP 自动执行成像操作
- 实时流上运行 ONNX 去噪等深度学习处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: **ScopeOne** is a high-performance open-source microscopy control platform built with C++ and Qt. It is designed as
> L30: - **Headless and AI Agent ready:** Run Core and the Local API without a window (`ScopeOne --headless`), automate wi
> L87: `ScopeOneMcpServer` is a standalone C++ MCP server bundled with ScopeOne (MCP protocol `2025-06-18`, `stdio` transp

## 星数曲线

```mermaid
xychart-beta
    title "Experimental-Microscopy-Lab/ScopeOne 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0842d6637dbc` · [字段定义](../../DATASET.md)*
