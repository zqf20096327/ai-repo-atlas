# uiotos/hubport

⭐ 3 · CC-BY-4.0 · 推送 2026-11-19 · [GitHub](https://github.com/uiotos/hubport) · [官网](https://www.hubport.cn/) · 组织维护 · 中文 README

**面向设备集成场景的 AI 原生物联网平台，上传文档生成协议驱动**

HubPort 定位为设备与系统集成基础平台：用户提供接口文档（PDF/Word/URL/SDK 或一句话描述），由 AI 生成协议驱动与点表并通过冒烟测试验证连接，结果存为可复用的能力资产。运行时零 AI 依赖、确定性执行、完全离线；设备能力可通过 MCP/CLI/Skills 被 Cursor、Codex 等 AI 工具调用，带权限与审计。提供 Windows/macOS/Linux/Android 安装包，私有化部署，免费版含 AI 对话与接入引擎，单机与平台许可增加 OT 侧 API、时序存储、集群与多租户。仓库不含产品源码，仅发布产品信息与下载入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 上传接口文档自动生成协议驱动与点表，标准协议无需编码
- 100+ 工业协议驱动（Modbus、OPC UA、BACnet、MQTT、西门子 PLC 等）
- 运行时零 AI 依赖，确定性执行、完全离线
- 原生 MCP/CLI/Skills，设备能力可供 AI 工具调用

## 适用场景

- 工厂/园区/数据中心里接入碎片化协议的存量设备
- 为无法改造的老旧系统做非侵入式封装并开放能力
- 让 AI agent 通过 MCP 安全调用真实设备
- 国产化环境（达梦/人大金仓/鸿蒙/openEuler）下的私有化部署

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: An AI-native IoT platform and the connection & integration foundation for AI applications.
> L26: |**AI driver generation**|Upload interface docs (PDF / Word / URL / SDK) or describe the device in one sentence; Hu
> L27: |**Studio / Runtime separation**|AI is used at creation time. The runtime has zero AI dependency, executes determin

## 星数曲线

```mermaid
xychart-beta
    title "uiotos/hubport 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `23d01fedd793` · [字段定义](../../DATASET.md)*
