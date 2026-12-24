# doctarock/local-ai-home-assistant

⭐ 20 · JavaScript · GPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/doctarock/local-ai-home-assistant) · [官网](https://derek.net.au) · 个人维护

**本地自托管 AI 助手，接入 Home Assistant 控制设备**

基于 Node.js 的自托管 AI 助手 Nova，以本地 LLM（经 Ollama）为执行核心，接入 Home Assistant 实现设备发现、状态读取与服务调用。提供队列化任务生命周期、多专家模型路由、语音识别与信任阈值控制、3D 头像界面、Qdrant 检索索引、Docker 沙箱工具执行与插件系统。工具在受限容器内运行，LLM 不直接获得宿主 shell。README 提示语音安全与邮件信任缺乏防欺骗保护，仅建议本地环境使用；L5 表明 Nova 已被新一代 agent 取代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言任务队列与多专家模型路由（本地及局域网 Ollama 端点）
- Home Assistant 设备发现、状态读取与服务调用
- Docker 沙箱工具执行：只读根文件系统、能力丢弃、资源限额
- 语音指纹识别与基于信任阈值的命令允许/拦截机制

## 适用场景

- 在家用 Home Assistant 上用本地模型跑隐私优先的语音助手
- 把自然语言指令转成设备自动化动作
- 在沙箱内让 LLM 执行工具任务并审批高风险操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L54: - Secure IoT / Home Assistant instance registration and worker tools for device discovery, state readout, and servi
> L217: - Host Node.js observer process (`node server.js`)
> L218: - Ollama endpoint(s) for model execution
> L225: - A local AI operations console

## 星数曲线

```mermaid
xychart-beta
    title "doctarock/local-ai-home-assistant 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-25 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `df6549ccef6a` · [字段定义](../../DATASET.md)*
