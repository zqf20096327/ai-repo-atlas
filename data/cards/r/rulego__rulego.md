# rulego/rulego

⭐ 1,665 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rulego/rulego) · [官网](https://rulego.cc) · 组织维护 · 中文 README

**Go 轻量组件化规则引擎：编排数据流与业务规则**

基于 Go 的嵌入式、组件化规则引擎框架，通过 JSON DSL 定义规则链（DAG），对消息进行过滤、转换、分发、聚合等处理；内置 HTTP/MQTT/TCP/UDP/Kafka 等多种 Endpoint 与常用组件，支持动态更新规则链而无需重启应用、Go 插件动态加载、子规则链嵌套与 AOP 扩展。无外部中间件依赖，可嵌入现有应用或独立部署为中间件，附性能测试（树莓派 2 约 19M 内存）。适用场景包括低代码、IoT、边缘计算、数据集成与工作流自动化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON DSL 定义规则链，支持运行时动态更新且无需重启
- 内置 HTTP/MQTT/TCP/UDP/Kafka/Schedule 等 Endpoint 与多种组件
- 支持嵌入与独立部署双模式，无外部中间件依赖
- 通过 Go 插件动态加载组件，提供 AOP 与上下文隔离机制

## 适用场景

- 在边缘服务器上预处理、过滤和聚合设备数据后再上云
- IoT 场景按规则链判断设备数据并触发邮件、告警等动作
- 作为胶水层连接 SSH、webhook、Kafka、数据库等异构系统
- 将频繁变化的业务逻辑封装为组件进行编排和热替换

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: `RuleGo` is a lightweight, high-performance, embedded, orchestrable component-based rule engine built on the Go lan
> L23: It has a wide range of application potential in low-code, business code orchestration, data integration, workflows,
> L65: * **Low Code:** For example, low-code platforms, iPaaS systems, ETL, LangFlow-like systems (interfacing with large 

## 星数曲线

```mermaid
xychart-beta
    title "rulego/rulego 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1639 --> 1667
    line [1641, 1642, 1644, 1648, 1650, 1652, 1656, 1658, 1659, 1660, 1662, 1663, 1664, 1665, 1665]
```

2026-12-04 1,641 → 2027-01-02 1,665（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f3c28111dff1` · [字段定义](../../DATASET.md)*
