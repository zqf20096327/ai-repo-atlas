# AbstractionsLab/idps-escape

⭐ 17 · Python · AGPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/AbstractionsLab/idps-escape) · [官网](https://abstractionslab.github.io/idps-escape/website/product-presentation.html) · 组织维护

**面向中小企业与SOC的ML驱动入侵检测与自动化响应系统**

CyFORT 子项目，实现基于 MAPE-K 的安全编排自动化响应（SOAR）：RADAR 提供浏览器 GUI，端到端部署 Wazuh 管理器/代理并组合签名检测（Wazuh/Suricata）与随机截断森林流式异常检测，按风险分级触发封禁 IP、锁定账户等自动响应；SONAR 提供 SIEM 导向的多变量时间序列异常检测，默认图注意力深度模型（MTAD-GAT 路线），支持可插拔检测器与标注数据评估（precision/recall/F1）。异常以 Wazuh 规则 100500–100519 产生告警。ADBox 为遗留研究框架，声明仅用于研究延续。部署前需进行安全评估，SONAR 处于 TRL 6 以内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- RADAR：签名+ML 混合检测、风险分级自动化响应（封 IP/锁账户/停服务）与全 GUI 部署管理
- SONAR：可插拔多变量检测器（mv/pca/ewma），在标注数据上报告 F1、检测延迟与每日误报
- 异常输出转化为 Wazuh 告警（规则 100500–100519），支持实时/批量/历史三种模式
- Docker 脚本构建镜像，Poetry 管理依赖，debug 模式离线跑通训练→检测→报告

## 适用场景

- 为 Wazuh 环境增加机器学习异常检测与自动响应
- SOC/CERT 部署场景化的威胁检测与事件工单创建
- 在标注数据上评估和校准异常检测模型阈值

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: IDPS-ESCAPE (Intrusion Detection and Prevention System - Enhanced Security through a Cooperative Anomaly Prediction 
> L15: We adopt a **hybrid detection approach** for defense-in-depth against known and emerging threats, combining signatu
> L46: - **Multivariate time-series AD with pluggable detectors**: `mvad` (default), a graph-attention deep model in the l

## 星数曲线

```mermaid
xychart-beta
    title "AbstractionsLab/idps-escape 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `47a94404fd8d` · [字段定义](../../DATASET.md)*
