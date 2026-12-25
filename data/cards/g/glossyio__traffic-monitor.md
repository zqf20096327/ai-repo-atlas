# glossyio/traffic-monitor

⭐ 139 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/glossyio/traffic-monitor) · [官网](https://www.trafficmonitor.ai) · 组织维护

**开源路边计数器：摄像头+雷达统计行人/骑行/车辆及车速**

部署在路边的隐私优先交通计数器，由 Raspberry Pi 5、摄像头与多普勒雷达组成，检测经过的人车类型、方向与速度，写入设备本地 SQLite。默认不存图像视频，人脸与车牌识别关闭，数据可经 Wi-Fi 热点用浏览器下载后在 Python/R/SQLite 工具中分析。软件以 Node-RED 流与容器化 Frigate 等组件构成，用 Ansible 与 Podman 一键安装到 Raspberry Pi OS，安装耗时约 20-30 分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 摄像头物体检测 + 多普勒雷达测速融合为同一事件记录
- 边缘运行无需云，数据本地 SQLite 存储，无图像/视频入库
- 默认关闭人脸与车牌识别，隐私优先设计
- GPL-3.0 开源，Node-RED 流可打开与改接

## 适用场景

- 在街道/校门口统计步行、骑行与机动车流量和车速
- 交通倡导者采集并分享街道使用数据
- 评估广场改造等街道变化前后的通行状况

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L6:  A Raspberry Pi, a camera, a Doppler radar, and this open source software count everyone who goes by, and how fast.
> L97: |See and follow each object|Frigate, on a Hailo or Coral accelerator|`container/frigate`|

## 星数曲线

```mermaid
xychart-beta
    title "glossyio/traffic-monitor 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-19", "2026-12-25"]
    y-axis "stars" 137 --> 140
    line [138, 139, 139]
```

2026-11-26 138 → 2026-12-25 139（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d057f0495567` · [字段定义](../../DATASET.md)*
