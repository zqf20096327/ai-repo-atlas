# Yehua-1145/Arkstar-Host

⭐ 6 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Yehua-1145/Arkstar-Host) · [官网](https://yehua-1145.github.io/Arkstar Host/) · 个人维护 · 中文 README

**免 root 在旧安卓手机上托管 QQ 聊天机器人框架的 APK 宿主**

一个安卓 APK，内置 PRoot Ubuntu 容器，在无 root、无 Shizuku、无常开电脑的条件下运行 AstrBot/NoneBot2/Koishi/Trss-Yunzai 等机器人框架，框架经 NapCat 的 OneBot v11（127.0.0.1:3001）接入 QQ。宿主负责容器、保活、自愈、扫码换码、端口与配置管理：协议端掉线自动拉起、二维码过期自动换码、框架崩溃自动重启，全部框架挂掉时由内置机器人接管回复。模型侧由用户在控制台填 OpenAI 兼容 Key。采用非商业许可，声明不属于 OSI 开源；QQ 协议端上游已停止更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 免 root/免 Shizuku 的 PRoot Ubuntu 容器，一个 APK 装完即用
- 4 个框架真机验证，manifest 驱动可接入新框架
- 自动换码、看门狗重拉、框架崩溃自愈与内置机器人兜底
- 本机 HTTP API 供框架调用抓图/发消息/截图等能力

## 适用场景

- 把闲置旧安卓手机变成常开的 QQ 机器人宿主
- 在低端手机上部署并切换多个聊天机器人框架
- 不依赖电脑/VPS 完成扫码登录与容器配置

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L20: Arkstar Host 是中间那一层：**它不实现机器人逻辑，只当宿主**——
> L27: │  · 容器：内置 PRoot Ubuntu，免 root / 免 Shizuku  │
> L68: 4. 控制 → 模型：填 OpenAI 兼容的 Key，点「测当前模型」

## 星数曲线

```mermaid
xychart-beta
    title "Yehua-1145/Arkstar-Host 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-05 6 → 2026-12-10 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d13adb8828d2` · [字段定义](../../DATASET.md)*
