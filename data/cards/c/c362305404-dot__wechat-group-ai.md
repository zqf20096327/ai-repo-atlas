# c362305404-dot/wechat-group-ai

⭐ 7 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/c362305404-dot/wechat-group-ai) · 个人维护 · 中文 README

**给 Windows 微信群用户：后台只读监听群消息并生成台账的本地 AI 助手**

面向 Windows 微信 4.x 的桌面 AI 助手，通过系统级 UI Automation 只读读取群界面文本，不注入进程、不代发消息。内置 5 个本地工具的深度思考 Agent、可视化定时收集任务与持久化台账（导出 Excel），自动解析群内 PDF/Office 文件并调用 Windows 原生离线中文 OCR 读取图片。聊天缓存与密钥全部本地存储，模型请求直连用户配置的官方接口。提供 Windows 安装包，也可源码运行；仅支持 Windows 10/11 与微信 4.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Windows UIA 只读读取微信 4.x 群消息，声明零封号风险
- 5 个本地工具的多步深度思考 Agent（检索/深读文件/台账读写/导出 CSV）
- 定时收集任务与持久化台账，自动去重并导出 Excel
- 自动解析 PDF/Office 群文件，调用 Windows 原生离线中文 OCR

## 适用场景

- 定时扫描小区二手闲置群，自动生成在售/降价/已出台账
- 过滤家长群通知，提取作业要求与截止时间生成待办表
- 统计群里多人报价、接龙，输出带合计的对比表

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19:  把你的 Windows 微信群变成「后台静默监听 · 深度思考 · 定时制表」的私有 AI 台账引擎。
> L48: ### 2. 多步深度思考 Agent · 像助理一样主动核对
> L74: - 内置 **DeepSeek、智谱清言（免费额度）、通义千问、Kimi、豆包（火山方舟）** 与 **自定义接口（OpenAI 兼容 / Google Gemini 原生）**。

## 星数曲线

```mermaid
xychart-beta
    title "c362305404-dot/wechat-group-ai 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 8
    line [4, 7]
```

2026-12-25 4 → 2026-12-26 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4494b6c7ebf8` · [字段定义](../../DATASET.md)*
