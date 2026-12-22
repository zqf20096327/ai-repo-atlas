# mahdieslaminet/4G-5G-Mobile-Signal-Coverage-in-a-Factory

⭐ 25 · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/mahdieslaminet/4G-5G-Mobile-Signal-Coverage-in-a-Factory) · [官网](https://scholar.google.com/citations?user=lAdzrOoAAAAJ&hl=en) · 个人维护

**工厂私有 4G/5G 覆盖与 URLLC 规划微服务**

面向工业 IoT 场景的 RF 传播与站点资质评估微服务：将 3GPP TR 38.901 InF-DH 确定性路径损耗模型与梯度提升的阴影衰落残差校正结合，输入工厂几何、金属杂物密度与 gNodeB 坐标，输出 RSRP/RSRQ/SINR 体素化覆盖热图与预测结果。提供 FastAPI REST 接口，支持数字孪生集成、盲区识别与基站位置/天线倾角建议，通过 Docker 与 Docker Compose 部署，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3GPP TR 38.901 InF-DH 路径损耗模型 + 机器学习残差校正的混合架构
- 生成体素化 RSRP/RSRQ/SINR 三维覆盖热图
- 识别盲区并推荐基站坐标与天线倾角
- FastAPI REST 端点，提供 curl 验证示例

## 适用场景

- 工厂私有 5G 部署前的覆盖仿真与站点规划
- 为 AGV 与工业机器人验证 URLLC 连通性
- 将覆盖预测接口接入数字孪生系统

## 场景标签

 · 领域:无线通信/工业 IoT

## 证据(README 行号)

> L11: An Industrial IoT (IIoT) spatial RF propagation and site qualification microservice for private 4G LTE / 5G NR fact
> L44: - **3D Spatial Coverage Heatmaps:** Generates voxelized RSRP, RSRQ, and SINR coverage maps across multi-aisle produ

## 星数曲线

```mermaid
xychart-beta
    title "mahdieslaminet/4G-5G-Mobile-Signal-Coverage-in-a-Factory 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-22"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-13 25 → 2026-12-22 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `dd5c760ad8df` · [字段定义](../../DATASET.md)*
