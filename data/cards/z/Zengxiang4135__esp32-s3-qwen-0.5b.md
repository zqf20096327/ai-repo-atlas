# Zengxiang4135/esp32-s3-qwen-0.5b

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Zengxiang4135/esp32-s3-qwen-0.5b) · 个人维护 · 中文 README

**让 Qwen2.5-0.5B 在单片 ESP32-S3 上自行完成推理**

运行在单块 ESP32-S3 上的 Qwen2.5-0.5B-Instruct 推理实验项目：模型权重存于 PC，经 Wi-Fi/TCP 以 256 KB 分块流式传输到开发板，全部矩阵乘与反量化在板载双核 Xtensa 上执行，PC 仅充当存储、键盘与显示。作者明确定位为 bring-up 测试而非产品：每 token 生成计时表、分层数据与温度读数，量化方案提供 int8 与 4-bit 两种打包格式。固件用 ESP-IDF 构建，主机端为 Python 脚本。限制包括速度缓慢（8 token 约 20–45 分钟）、每次上电仅运行一轮、无 SD 卡槽。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 权重经 Wi-Fi/TCP 分块流式传输（256 KB 块 + CRC32 校验 + 4 槽预取），全部 matmul 在设备端双核执行
- 提供 .eq8 单文件打包格式（权重+逐行 scale+tokenizer），int8 与 int4 两种量化
- 每 token、每层的完整计时轨迹与芯片温度测量输出
- int8/4-bit 两种配置的实测吞吐与对照 f32 参考的 token 匹配率数据

## 适用场景

- 验证单片 ESP32-S3 能否独立完成 0.5B 模型推理
- 研究 MCU 上 LLM 推理的 I/O 与计算耗时分布
- 复现或扩展嵌入式端侧量化推理实验

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: Running **Qwen2.5-0.5B-Instruct** on a single **ESP32-S3** — no cloud, no PC inference.
> L13: This project does neither: the PC is only **storage + keyboard + display**. Every layer, every matmul, every
> L14: dequantization runs on the two Xtensa cores.

## 星数曲线

```mermaid
xychart-beta
    title "Zengxiang4135/esp32-s3-qwen-0.5b 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9d25ad5646ba` · [字段定义](../../DATASET.md)*
