# HoneyMeta/SmartMOM

⭐ 22 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/HoneyMeta/SmartMOM) · [官网](https://www.honeymeta.com) · 组织维护 · 中文 README

**离散制造工厂的开源 MES/MOM，内置 ERP 与 AI 助手**

面向离散制造（铸造、机加工）工厂的制造运营管理/制造执行系统，按 ISA-95 活动领域覆盖生产、质量、维护、库存四块运营，并自带销售、采购、MRP、成本的 ERP 模块，也可切换外部 ERP 对接模式。后端 Python（FastAPI、SQLAlchemy），前端 Vue 3，支持 SQLite/PostgreSQL，装在工厂自有服务器。设备接入支持 MQTT、Sparkplug B、OPC UA、Modbus TCP 等协议；AI 功能默认关闭，需管理员配置 OpenAI 兼容接口后开启，助手在用户权限范围内做只读查询，写操作需确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 ISA-95 覆盖生产/质量/维护/库存运营并内置 ERP（销售、采购、MRP、成本）
- 直连设备采数：MQTT、Sparkplug B、OPC UA、Modbus TCP，OEE 由事件自动计算
- AI 助手按用户权限做只读查询，写操作先出草稿经确认；支持 MCP 接口与智能体编排
- 自带示范工厂 24 小时录制数据回放与 SimFactory 实时仿真

## 适用场景

- 铸造厂、机加工厂的生产工单、报工与追溯管理
- 通过 MQTT/OPC UA/Modbus 接入设备做实时监控与 OEE
- 工厂需要带审批流和数据权限的私有化 MES 部署
- 用 AI 助手按权限查询工厂数据并起草维修单等写操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L31: 蜂元智能 MOM（SmartMOM）是给离散制造工厂用的开源 MOM / MES，最先为铸造厂、机加工厂和铸造 + 机加一体化工厂设计。
> L47: - AI 助手只在当前用户的权限和数据范围内做只读查询，要写数据时先出草稿，用户确认后才执行。

## 星数曲线

```mermaid
xychart-beta
    title "HoneyMeta/SmartMOM 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 9 --> 23
    line [10, 11, 14, 16, 17, 18, 22]
```

2026-12-05 10 → 2026-12-20 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `523d59a592f6` · [字段定义](../../DATASET.md)*
