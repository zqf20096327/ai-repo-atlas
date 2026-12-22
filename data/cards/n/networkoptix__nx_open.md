# networkoptix/nx_open

⭐ 85 · C++ · 推送 2026-12-21 · [GitHub](https://github.com/networkoptix/nx_open) · [官网](https://networkoptix.com) · 组织维护

**给 Powered-by-Nx VMS 开发者的开源组件与桌面客户端源码库**

Network Optix Meta 平台的开源组件仓库，包含用于构建所有 Powered-by-Nx 产品（含 Nx Witness VMS）的源码与规范；当前可从本仓库构建的主要组件是 VMS Desktop Client，另有可独立使用的 Nx Kit 库。README 覆盖 Windows/Linux/macOS 的构建环境搭建、CMake 构建脚本用法、可执行文件签名、运行方式，以及与 VMS Server 的版本兼容规则；VMS Server 源码未公开，客户端需连接公开发布的兼容 Server。采用 MPL 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 VMS Desktop Client 的完整构建流程（build.sh/build.bat 脚本 + CMake）
- 支持 Windows/Linux/macOS 三平台及 ARM 交叉编译
- 通过 Customization Package 定制客户端品牌
- 内含可独立使用的 Nx Kit 库

## 适用场景

- 从源码构建和定制 Nx VMS 桌面客户端
- 基于开源组件开发 Powered-by-Nx 产品
- 为 VMS 客户端做品牌定制与二进制签名

## 场景标签

 · 领域:视频监控管理平台

## 证据(README 行号)

> L7: This repository `nx_open` contains **Network Optix Meta Platform open-source components** - the
> L8: source code and specifications which are used to build all Powered-by-Nx products including Nx
> L11: Currently, the main VMS component which can be built from this repository is the Desktop Client.

## 星数曲线

```mermaid
xychart-beta
    title "networkoptix/nx_open 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-22"]
    y-axis "stars" 83 --> 86
    line [84, 85, 85]
```

2026-11-23 84 → 2026-12-22 85（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `fee9b77dc7ae` · [字段定义](../../DATASET.md)*
