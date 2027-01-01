# i-anasop/aeris

⭐ 7 · HTML · MIT · 推送 2026-12-26 · [GitHub](https://github.com/i-anasop/aeris) · [官网](https://getaeris.vercel.app) · 个人维护

**基于 ESP32 Wi-Fi CSI 的无接触活动识别研究原型**

用 ESP32 采集 2.4 GHz Wi-Fi 信道状态信息（CSI），经 USB 串口传给本地 Python 宿主程序，信号窗口归一化后由共享的一维 CNN 分类，浏览器仪表盘显示信号与预测结果。当前模型支持静息、步行、拍手、深蹲、跳跃五个标签。本地支持带知情同意的数据采集（CSV）、用本地数据集训练与评估模型；公开站点仅为保存结果的演示，不采集访客数据。仓库未指定许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ESP32 经 USB 串口实时流式输出 CSI，浏览器实时查看预测
- 1D-CNN 支持 Quiet/Walking/Clapping/Squatting/Jumping 五类
- 本地引导式采集器记录带标签 CSI（需逐次知情同意）
- 本地数据集可训练/评估，仿真实验室与实时宿主共用同一 checkpoint

## 适用场景

- 无需摄像头与麦克风的室内粗粒度活动识别实验
- 自采 CSI 数据训练与评估动作分类模型
- Wi-Fi 感知教学或课程演示

## 场景标签

 · 领域:物联网/传感与活动识别研究

## 证据(README 行号)

> L14: Aeris explores whether changes in a 2.4 GHz Wi-Fi signal can reveal broad movement patterns. An ESP32 captures Chan
> L22: - **Real-time sensing:** Stream CSI from an ESP32 over USB and view model predictions in the browser.
> L143: - Aeris does not identify individuals or estimate exact positions, and it should not be used for safety-critical d

## 星数曲线

```mermaid
xychart-beta
    title "i-anasop/aeris 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-18 4 → 2027-01-01 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d3a11a3ade78` · [字段定义](../../DATASET.md)*
