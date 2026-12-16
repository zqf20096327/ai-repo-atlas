# ds-kimi/keytremor

⭐ 318 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ds-kimi/keytremor) · 个人维护

**从 MacBook 运动传感器读取击键的安全研究工具**

keytremor 是基于 Apple Silicon MacBook 内置加速度计与陀螺仪的非声学击键推断实现：任意应用在 macOS 26 可无权限以 800 Hz 读取传感器，每颗按键产生的机壳振动不同，小型残差 CNN 据此识别字符，再经语言模型解码成词；在未见过的打字会话上恢复 87.9% 字符。仓库提供浏览器游戏演示、完整评估（`keytremor eval`）、防御工具（进程传感器占用检查与触觉电机干扰）与隐私说明。仅限自有设备与非商业安全研究，模型需目标用户本人打字数据训练，评估样本来自单打字者单台设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加速度计+陀螺仪推断击键，130 ms 振动窗口识别按键
- 未知会话上 87.9% 字符恢复率，附完整评估与混淆矩阵
- 防御工具：whoreads 列出占用传感器的进程，shield 触觉电机干扰
- 全部本地运行，不上传数据

## 适用场景

- 在自己的 MacBook 上复现并验证传感器侧信道风险
- 检测哪些进程正在读取运动传感器
- 研究击键推断与防御的评估方法

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: Apple Silicon MacBooks have an accelerometer and a gyroscope inside. On macOS 26 any app can read them 800 times a 
> L43: A small residual network learns what each of your keys feels like from a few minutes of your typing. After that it 
> L93: |`keytremor eval`|the full evaluation: kNN, CNNs, gradient boosting, nested model selection by session|


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9eb3a57df93b` · [字段定义](../../DATASET.md)*
