# aazif2914/zeno

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/aazif2914/zeno) · 个人维护

**本地优先的个人 AI 代理：屏幕感知、来源记忆、审批式自动化**

以 Python 运行的本地优先个人 AI 代理，覆盖工作台与业务场景：屏幕感知（窗口变化时本地 OCR/视觉读取）、带来源标注的 SQLite 记忆、答案引用来源否则拒绝作答、重要操作进入审批队列。模型接入路径包括 OpenCode 桌面服务、本地 opencode serve、直接 API 与免费模型阶梯，可在 Keys Hub 粘贴各家 API key 或任意 OpenAI 兼容端点，OpenCode 路径免 key。语音链路为离线语音识别（faster-whisper，可选）加多引擎语音合成（Edge/Piper/SAPI/espeak-ng，带自动回退），默认开启伴随模式与唤醒词。可在 2 核/8GB 笔记本上运行，Windows 提供 Zeno.bat 桌面窗口入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕感知与全屏视觉读取（本地 OCR 回退）
- 记忆条目带来源 URL/文件与时间戳，回答引用来源否则弃答
- 审批队列拦截发布/改价/付款/删除等关键操作
- OpenCode 路径免 key，支持自定义 OpenAI 兼容端点

## 适用场景

- 本地管理个人日程、提醒、文件与系统操作
- 通过语音指令控制浏览器与桌面任务
- WooCommerce 店铺运营监控与竞品价格观察
- 摄取 YouTube 频道/播放列表生成带来源的知识条目

## 场景标签

`AI 助手` `OCR` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L9: A lightweight, local-first personal AI agent — your chief of staff for your
> L31: - **Every brain door** — OpenCode desktop-app service, local `opencode serve`,
> L53: - **Memory that grows** — facts and knowledge items in local SQLite, each

## 星数曲线

```mermaid
xychart-beta
    title "aazif2914/zeno 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `471d4dd92172` · [字段定义](../../DATASET.md)*
