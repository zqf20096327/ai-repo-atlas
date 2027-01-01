# skydost-team/skydost

⭐ 7 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/skydost-team/skydost) · [官网](https://skydost-team.github.io/skydost/) · 组织维护

**给 Windows 用户的隐私优先语音桌面代理**

面向 Windows 10/11 的免费开源桌面语音代理：以英语、泰卢固语或 Tanglish 语音/打字方式发出指令，代理在当前应用内点击、输入、滚动并核验执行结果，无法核验时会如实说明。默认 Strict Privacy Shield，密钥仅存于 Windows Credential Manager，无自建服务器与遥测；免费层在 Gemini、Groq、OpenRouter 间故障转移。当前为 alpha 版，未代码签名，通过源码 ZIP 加 SHA256 校验与 bat 脚本安装，需自备 Python 3.11+ 与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Telugu/English/Tanglish 语音与打字指令，回复界面为英文
- 密钥仅存 Windows Credential Manager，无遥测，Strict Privacy Shield 默认开启
- 指针点击带命中核验，含 polarity guard（否定指令不执行）
- 免费层模型在 Gemini/Groq/OpenRouter 间 failover

## 适用场景

- 免手操作电脑：语音打开应用、切换标签页、输入长文本
- 用泰卢固语/Tanglish 自然口语控制 Windows
- 希望密钥不出本机、无遥测的桌面自动化

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Talk to your laptop the way you naturally speak — English, Telugu, or Tanglish. SkyDost works hands-free in the app
> L47:  SkyDost banner Privacy First, built in Strict Privacy Shield on by default, Blind Messenger mode in Settings, keys
> L64: - **Telugu / English / Tanglish commands** — say it how you speak: `youtube open chey`, `paata pettu`, `linkedin op

## 星数曲线

```mermaid
xychart-beta
    title "skydost-team/skydost 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 6, 7, 7]
```

2026-12-27 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `adf5524619d5` · [字段定义](../../DATASET.md)*
