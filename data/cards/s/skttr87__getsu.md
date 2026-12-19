# skttr87/getsu

⭐ 36 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/skttr87/getsu) · [官网](https://skttr87.github.io/getsu/) · 个人维护

**给 Windows 用户在任意应用中实时消除麦克风噪音的离线工具**

Getsu 是 Windows 桌面应用，通过 VB-CABLE 虚拟声卡介入麦克风链路，处理路径为 80 Hz 低通滤波 → RNNoise 神经网络降噪 → 噪声门，输出干净音频供所有使用默认麦克风的应用读取。提供托盘应用与 getsu-cli 命令行（清理音频文件、设备诊断、增益/电平选项）。100% 离线运行，仅用 CPU，声明无网络连接与遥测。仅支持 Windows 10/11 64 位，安装包未签名，依赖捐赠软件 VB-CABLE。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RNNoise 神经网络降噪 + 噪声门的实时音频处理链（约 0.2 ms/10 ms 音频）
- 系统级虚拟声卡方案，所有应用一次接入，无需逐应用插件
- getsu-cli 命令行清理音频文件，支持 --music-mode/--auto-level/--report-json 等选项
- 零网络连接与零遥测，源码内置无连接测试

## 适用场景

- 在 Discord、Zoom、OBS 和游戏中实时过滤键盘、风扇与环境噪音
- 没有 RTX 显卡或不想付订阅费用时做麦克风降噪
- 批量为录音文件降噪并输出逐帧 JSON 报告

## 场景标签

 · 领域:音频/语音处理工具

## 证据(README 行号)

> L28: Getsu sits between your microphone and your apps. It removes keyboard and mouse clicks, fan roar, air conditioning,
> L157: * **RNNoise** by Jean-Marc Valin (Xiph.Org, Mozilla): the neural network that suppresses noise. Built from source 
> L170: Microphone > 80 Hz rumble filter > RNNoise (CPU) > noise gate > CABLE Output

## 星数曲线

```mermaid
xychart-beta
    title "skttr87/getsu 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-18", "2026-12-19"]
    y-axis "stars" 25 --> 34
    line [26, 27, 28, 29, 30, 31, 33, 33]
```

2026-11-20 26 → 2026-12-19 33（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `48d8a749a38c` · [字段定义](../../DATASET.md)*
