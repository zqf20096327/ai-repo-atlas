# marcuslong0618/JarvisAI-public

⭐ 11 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/marcuslong0618/JarvisAI-public) · 个人维护 · 中文 README

**本地优先的跨端个人 AI 助手：手机+桌面+云账户**

本地优先的个人 AI 中枢，采用单仓双端架构：手机端为 React Native/Expo 应用（全屏聊天、文件管理、JAI 智能中枢、离线 JME 记忆库）；桌面端为 Tauri 2 + 内嵌 Python FastAPI 的 macOS/Windows 原生客户端，提供 JME 记忆、CC Switch 只读成本看板、文件检索与 HTTP 206 流媒体、受控系统运维。云端账户、积分额度与 LLM 网关为闭源商业服务，客户端按地址接入；限制：云端服务端代码不随本仓库提供，部分能力仍在规划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 手机端 Expo App 与 Win/Mac Tauri 2 桌面端单仓协同，局域网自动发现配对
- 双模 JME 记忆库：桌面在线 + App 离线 SQLite 双向增量同步
- JAI 智能中枢：快慢模型路由、L0-L3 审批分级、web_search→web_fetch 两步深读、8 种 Generative UI 卡片
- HTTP 206 流媒体免下载播放，支持 Infuse/VLC/nPlayer/SenPlayer 拉起

## 适用场景

- 在手机与电脑间建立统一记忆的个人 AI 助手
- 通过局域网配对让手机检索电脑文件与流媒体播放
- 用受控系统管家执行废纸篓清理、brew/winget 安装等本机运维
- 接入商业云服务进行多设备记忆同步与积分计费对话

## 场景标签

`AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L26: **JarvisAI** 是本地优先的跨端个人 AI 中枢，现已演进为**「手机端 Expo App + 轻量化 Win/Mac 原生桌面端」开源单仓 + 独立闭源云端服务**的双仓架构：
> L28: - **手机端（iOS / Android，100% 兼容 Expo Go）**：React Native 0.88 + Expo SDK 58 + TypeScript；全屏沉浸聊天 + 左侧滑出抽屉（含独立 **「文件管理」*
> L143: |9|`JAI-01`|智能中枢：快慢模型路由、自主三态联网、`web_search -> web_fetch` 两步深读、8 种声明式可视化、免 Key 工具套件（行情/天气/计算）与 `L0–L3` 审批验证|P1|✅ 已于

## 星数曲线

```mermaid
xychart-beta
    title "marcuslong0618/JarvisAI-public 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 10
    line [4, 5, 7, 8, 9, 9]
```

2026-12-10 4 → 2027-01-02 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `33fdfd958b93` · [字段定义](../../DATASET.md)*
