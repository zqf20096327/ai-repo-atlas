# hali886/DG-LAB_Studio

⭐ 3 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/hali886/DG-LAB_Studio) · [官网](https://github.com/hali886/DG-LAB_Studio#readme) · 个人维护 · 中文 README

**DG-LAB 设备的模块化 Python 控制工作台，支持 AI/MCP 控制**

本地运行的 FastAPI Web 应用，将 DG-LAB 官方 BLE 与 SOCKET 协议封装为统一传输层，提供手动控制、波形工坊、插件系统、AI 控制与主题定制。支持 BLE V2/V3 直连、WebSocket V3/V4 中继（无电脑蓝牙时经 DG-LAB App 接入）与无设备演示模式，所有控制指令经过安全护栏与急停机制。AI 部分提供 15 个 MCP 风格工具、离线规则引擎与 OpenAI 兼容自定义 API 接入；Windows 提供单文件 EXE，其余平台需 Python >= 3.10 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全协议覆盖：BLE V2/V3、WebSocket V3/V4 中继、多种配件与演示模式
- AI 控制：15 个 MCP 风格工具 + 离线规则引擎 + OpenAI 兼容端点接入，附 stdio MCP 桥
- 波形工坊支持官方 .pulse 导入、zip 批量导入与 Canvas 绘制导出 HEX 帧
- 插件系统自动发现、热重载，插件与界面共用同一套安全限制

## 适用场景

- 无电脑蓝牙时通过 DG-LAB App + WebSocket 中继控制设备
- 给设备编写联动插件或接入游戏事件
- 通过聊天式 AI 界面或 MCP 客户端下发设备控制指令
- 导入并批量管理官方 App 导出的波形文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: > 基于 DG-LAB 官方全协议的**模块化 Python 控制工作台**。
> L10: 一个本地运行的 Web 应用（FastAPI + 原生前端，无构建步骤）：把 DG-LAB 官方公开的 BLE、SOCKET 协议统一封装成一套传输层，在此之上提供手动控制、波形工坊、插件联动、AI 控制与主题定制。所有控制指令都
> L18: - **AI 控制**（v0.2.5 增强）：MCP 风格工具集（15 个工具）+ 离线规则引擎（无需 API Key）/ 兼容 18 家模型服务的自定义 API，Agent 聊天式界面、Token 自动获取模型、自定义人设，附 
> L173: - 默认使用**离线规则引擎**（`local`），无需 API Key；也可接入**任意自定义 API**（OpenAI 兼容端点，见下节）。

## 星数曲线

```mermaid
xychart-beta
    title "hali886/DG-LAB_Studio 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `562bf55c16f3` · [字段定义](../../DATASET.md)*
