# itsramananshul/flick

⭐ 5 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/itsramananshul/flick) · [官网](https://flick.anshullabs.com/) · 个人维护

**语音/文字驱动的桌面电脑使用 Agent：代用户点击和输入**

跨 Mac、Windows、Linux 和 Android 的桌面自动化工具：用户通过语音或文字下达指令，Flick 借助所选 AI 服务生成操作，在既有应用中执行点击与输入，并通过读回字段或再次截屏校验结果。内置 Auto/Full access 两级安全模式，对删除、购买、发送等难撤销步骤先确认。语音转文字使用本地 Parakeet 模型（约 670 MB，可跳过改用键盘输入）。各平台提供安装包，Android 需自备可看图的模型服务地址与密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音与文字双输入，支持执行中打断、修改、追加和排队指令
- 本地 Parakeet 语音识别模型，语音不出设备
- Auto 模式对难撤销步骤先确认，Full access 可跳过确认
- 支持 ChatGPT/Claude 订阅登录、API key、Ollama 本地模型与自定义端点

## 适用场景

- 口述让电脑填表单、写备忘、搜网页并播放视频
- 无需 API key，用已有的 ChatGPT 或 Claude 订阅驱动桌面操作
- 通过 Flick Link 在手机上口述、让电脑执行
- 在 Linux 上接入 OpenAI 兼容端点或命令行 AI 控制桌面

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Say it or type it, and Flick does the clicking and typing in the apps you already use. Free and open source.
> L187: ## Choose your AI
> L197: - **A model on your own computer** (Mac): Ollama. No API key required.

## 星数曲线

```mermaid
xychart-beta
    title "itsramananshul/flick 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-20 4 → 2026-12-24 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8855e0fa7956` · [字段定义](../../DATASET.md)*
