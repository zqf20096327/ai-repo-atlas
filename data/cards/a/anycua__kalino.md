# anycua/kalino

⭐ 139 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/anycua/kalino) · [官网](https://heykalino.com) · 组织维护 · 中文 README

**给个人用户的全双工语音桌面 Agent：说话即操作电脑**

Kalino 是一个语音驱动的桌面自动化 Agent，覆盖 macOS/Linux/Windows：语音在本地识别，模型返回点击、输入等操作，边听边执行，可中途改需求或说 wait 停止，发送/删除/付款前会请求确认。模型可接 ChatGPT 计划、各家 API key，或自托管 Qwen（OpenAI 兼容端点），自托管时数据不出本地。以单个编译程序发布，首次启动下载约 1 GB 语音模型，macOS 需授予屏幕录制等四项权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全双工语音：边听边执行，中途改需求即重新规划
- 语音始终本地识别，自托管时截图与指令不上云
- 支持 ChatGPT 计划登录、API key 或 OpenAI 兼容自托管服务器（如 vLLM）
- 操作前确认机制与 14 天本地会话记录

## 适用场景

- 用语音让电脑整理文件、填表格、下单（付款前确认）
- 在应用中通过语音完成点击和输入操作
- 隐私敏感场景下自托管模型，数据不离开本机
- 中文语音控制（--lang zh）

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L22: Kalino is the open-source Skydive: a voice agent for your computer. Say what you want, and it clicks, types and ope
> L102: |`kalino --server http://127.0.0.1:8000/v1`|this time, your own model server, any OpenAI-compatible endpoint such 

## 星数曲线

```mermaid
xychart-beta
    title "anycua/kalino 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 55 --> 146
    line [62, 139]
```

2026-12-26 62 → 2026-12-27 139（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fc9fe80e5b0b` · [字段定义](../../DATASET.md)*
