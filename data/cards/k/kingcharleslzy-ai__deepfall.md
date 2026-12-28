# kingcharleslzy-ai/deepfall

⭐ 41 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kingcharleslzy-ai/deepfall) · [官网](https://github.com/kingcharleslzy-ai/deepfall/releases/latest) · 个人维护 · 中文 README

**给 Mac/Windows 用户的 DeepSeek 专用桌面 AI 助手，语音跨应用替你操作电脑**

面向 Mac 与 Windows 双端的开源桌面 AI 助手，按 ⌥/Alt + 空格用语音或文字下指令，DeepSeek Flash 读取屏幕截图后跨应用执行点击、输入、核对等操作。关键机制：用苹果原生文字识别先把屏幕文字与坐标整理成表交给模型；优先后台控件点击；独立 DSH 专用后台进程与用户日常 DSH 隔离；检测到用户键鼠操作即暂停礼让；小窗与后台走私有管道、零监听端口。模型调用需自备 DeepSeek API Key，密钥存系统凭据管理器。README 标注当前为实验版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音/文字指令驱动模型看屏幕跨应用执行桌面操作
- 本机文字识别预标注屏幕坐标，提升点击定位
- 独立后台进程与零监听端口的隐私设计
- 可选「办公文档直编」扩展批量改 Word/Excel/PPT 与读生成 PDF

## 适用场景

- 说一句话让 AI 在浏览器、WPS、文本编辑间完成搜图做 PPT 等多步任务
- 读屏问答：让 AI 查看当前窗口并回答表格里的问题
- 批量修改点名的办公文档文件
- 国内网络不开代理即可安装并连接 DeepSeek

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3:  专为 DeepSeek 打造的开源桌面 AI 助手 · Mac 和 Windows 双端
> L5:  按一下 ⌥ + 空格 （Windows 是 Alt + 空格 ），说句话或打几个字。DeepSeek Flash 看着你的屏幕，跨应用替你把事做完。
> L24: - **专为 DeepSeek Flash 调优的中文桌控。** 中文界面，直接说中文就行；只围着这一个模型打磨：点得准、跑得快，你一接手它就让。

## 星数曲线

```mermaid
xychart-beta
    title "kingcharleslzy-ai/deepfall 星数(近 10 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4 --> 44
    line [7, 12, 15, 27, 28, 31, 33, 35, 36, 41]
```

2026-12-19 7 → 2026-12-28 41（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6b5a40d627a6` · [字段定义](../../DATASET.md)*
