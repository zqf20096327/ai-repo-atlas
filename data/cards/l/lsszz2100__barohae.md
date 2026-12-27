# lsszz2100/barohae

⭐ 5 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lsszz2100/barohae) · 个人维护

**Windows 桌面语音/聊天控件：说话即可自动完成点击输入操作**

悬浮于 Windows 桌面的小控件，用户说或输入请求后，它读取屏幕、移动自有指针、点击、键入并汇报结果。支持 Claude、GPT、Gemini 三种 AI，可通过网页登录（依赖各官方 CLI）或加密保存的 API key 接入。简单操作（打开网站/应用、滚动、音量）由本地即时命令处理、无需 AI 调用；可记录并按名重放例程。仅支持 Windows 10/11 与 Python 3.11+，无 macOS 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自有指针执行点击键入，运行过程可视化且可随时停止
- 本地即时命令处理简单操作，无需 AI 调用
- 支持例程录制与按名重放，会话记忆跨 AI 切换保留
- API key 经 Windows DPAPI 加密，本地服务器仅监听 127.0.0.1

## 适用场景

- 用一句话完成网页下单、填表等操作流程
- 口述让电脑打开应用、查找信息并朗读答案
- 把重复操作录成例程，之后按名一键重放

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Barohae (바로해, Korean for *"do it right away"*) is a small widget that floats on top of your Windows desktop. Say or
> L36: |🚀 **Simple things need no AI**|Opening sites and apps, tabs, scrolling and volume are handled on your PC, instantl

## 星数曲线

```mermaid
xychart-beta
    title "lsszz2100/barohae 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-26 5 → 2026-12-27 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c52e6196a9fe` · [字段定义](../../DATASET.md)*
