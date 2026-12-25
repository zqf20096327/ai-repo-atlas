# AlanECE/skycraft

⭐ 6 · PowerShell · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/AlanECE/skycraft) · 个人维护

**开源免费的 Windows 屏幕操作 AI 代理（对标 OpenAI Skydive）**

Windows 上的桌面 AI 代理：按 Ctrl+Espace 输入或口述任务，代理通过真实鼠标与键盘在屏幕上点击、打字完成操作。基于开源引擎 Freefall（MIT），支持本地模型（自动检测显卡/内存并一键安装）、Ollama 云端账号或 OpenRouter/Anthropic/OpenAI API key。提供会话记忆、AUTO/MANUEL 双模式、安装包与 PowerShell 一键脚本。仅支持 Windows 10/11 64 位；安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ctrl+Espace 唤起的屏幕操作代理，真实鼠标键盘执行任务
- 本地模型一键安装，按显卡/内存给出 Recommended/Possible, lent/Trop lourd 分级
- 会话记忆：后续任务继承已完成操作，支持历史会话恢复
- API key 经 Windows DPAPI 加密存储

## 适用场景

- 让 AI 代替我在浏览器和软件里完成点击与录入任务
- 无 API key、无订阅地在本地显卡上跑屏幕代理
- 敏感操作（支付、删除）用 MANUEL 模式逐步确认

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  L'alternative gratuite et open source à Skydive d'OpenAI : une IA qui voit ton écran, clique et tape à ta place. Su
> L6:  Tu appuies sur Ctrl+Espace , tu écris (ou dictes) ce que tu veux, et l'agent le fait sur ton PC avec la vraie souri
> L23: SkyCraft s'appuie sur le moteur open source Freefall (MIT). Sur Windows, Freefall 0.3.0 ne clique pas et ne tape pa

## 星数曲线

```mermaid
xychart-beta
    title "AlanECE/skycraft 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-20 4 → 2026-12-25 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `35c0478ca4cf` · [字段定义](../../DATASET.md)*
