# SherlockHems/agent-glasses

⭐ 45 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/SherlockHems/agent-glasses) · 个人维护 · 中文 README

**以智能眼镜为感知与显示的自主唤醒开源 AI agent**

由三部分组成：电脑上的 Python 大脑（意识流循环，自行决定何时醒来、是否开口）、安卓手机中继程序、Rokid 眼镜端程序。输入包括相机画面、麦克风、消息、日程和心率；无唤醒词，按写好的边界文件（grants.toml）自主行动，默认关闭对外发消息与花钱。意识流功能仅在电脑上以虚构数据验证过，真机验证的是漫游陪伴、提词、看图回答等模式；编译安装可交给 Claude Code/Codex 按 AGENTS.md 完成。MIT 许可，数据存本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无唤醒词的主动式意识流：自行决定醒来时机与是否开口，最短 20 秒、醒着时最长 10 分钟
- 真机验证功能：漫游开口提醒、接话提词、看图回答、第一视角录像合成
- 边界文件 grants.toml 控制权限，默认关闭对外发送、花钱、下单
- 可由 Claude Code/Codex 读 AGENTS.md 自动完成编译、安装、测试

## 适用场景

- 戴着 Rokid 眼镜出行时获得基于画面的主动提醒与提词
- 在电脑上体验和调试自主唤醒的意识流 agent
- 为镜片开发自定义 HUD 页面与皮肤

## 场景标签

`AI 助手` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L3: **An open-source agent that stays awake on its own, with smart glasses as its eyes, ears and display.** Nobody calls
> L56: |它先动手|连续意识流|一直醒着，自己定什么时候醒、说不说、做不做。见 brain/stream|电脑上，虚构数据|
> L174: - **眼镜**：只在 Rokid 眼镜（安卓系统、能开开发者模式、480×380 单绿屏）上跑通。别的安卓眼镜要换掉和厂商 SDK 说话的那一层，大脑、协议、界面不用动；要实现哪些接口写在 docs/PORTING.md。我们

## 星数曲线

```mermaid
xychart-beta
    title "SherlockHems/agent-glasses 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 49
    line [3, 19, 34, 45, 45]
```

2026-12-28 3 → 2027-01-02 45（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d33489fe37a9` · [字段定义](../../DATASET.md)*
