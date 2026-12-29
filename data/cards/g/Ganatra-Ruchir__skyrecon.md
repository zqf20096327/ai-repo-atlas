# Ganatra-Ruchir/skyrecon

⭐ 15 · HTML · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Ganatra-Ruchir/skyrecon) · [官网](https://skyrecon-neon.vercel.app) · 个人维护

**给安全分析师与蓝队的威胁检测与 IOC 分析面板**

Python (FastAPI) + React 的混合应用：粘贴威胁报告后提取并过滤 IOC（IPv4/域名/URL/哈希/邮箱/CVE），按来源信任度与 30 天半衰期计算置信度，用可读的规则表达式语言加 Isolation Forest 异常模型监控遥测数据。核心卖点是安全工程本身：字段级 AES-256-GCM 信封加密、盲索引、密钥轮换、Argon2id 密码、TOTP MFA、哈希链审计日志，并以读取原始数据库字节的测试证明加密有效。支持 STIX 2.1/MISP/CSV 导出与 MITRE ATT&CK 映射；单进程限流与异常模型状态是已声明的扩展限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IOC 提取含 Refang、重叠去重与 RFC1918 等误报范围过滤
- 置信度按来源信任封顶并随 30 天半衰期衰减
- 规则表达式语言为手写解析器，无 eval/exec 路径
- 字段级 AES-256-GCM 加密、盲索引与哈希链审计

## 适用场景

- 从威胁报告中提取 IOC 并监控遥测命中
- 对无规则可描述的流量异常（如大额外传）做检测
- 在加密与审计合规要求下存储威胁情报数据
- 将指标导出为 STIX/MISP 供既有情报流程使用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L32: You paste a threat report. SkyRecon pulls the indicators out of it, throws away the ones that would
> L58: **An anomaly model for what the rules miss.** Isolation Forest when scikit-learn is installed, a
> L70: **MITRE ATT&CK mapping and real export formats.** Alerts carry technique IDs, the overview shows

## 星数曲线

```mermaid
xychart-beta
    title "Ganatra-Ruchir/skyrecon 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-15", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `5549688d6dec` · [字段定义](../../DATASET.md)*
