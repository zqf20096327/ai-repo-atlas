# XRSPACE-Inc/perxona-connect-kit

⭐ 73 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/XRSPACE-Inc/perxona-connect-kit) · [官网](https://connect.perxona.ai) · 组织维护

**给 Web 应用添加会说话 3D AI 头像的 SDK 工具包**

Perxona Connect Kit 为 AI agent 提供可视化形象：将 `<sv-presenter>` Web Component 嵌入网页、桌面应用或浏览器扩展，连接 Perxona 聊天机器人或自带 LLM，调用 `present()` 即可让头像以唇形同步、情绪和动作播报文本。采用 secret/publishable 双密钥架构，浏览器端直连 Connect API 合成语音；配套 Studio 配置工具、Express 示例、VRM 头像上传器与 Embed 演示。依赖 Perxona Console 账号（免费计划起），计量调用受订阅与积分限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `<sv-presenter>` Web Component：一段元素+三次调用完成集成，支持 Electron/Chrome 扩展/kiosk
- 唇形同步、情绪与动作播报，可接 Perxona chatbot 或通过 `LLM_API_KEY` 自带 LLM
- VRM 上传器支持自有 `.vrm` 文件转为头像
- secret/publishable 双密钥模型，secret 仅存服务器端

## 适用场景

- 面试/销售/语言练习等培训场景的对话头像
- 酒店、诊所、门店的前台接待与礼宾形象
- 品牌主持人与新手上路引导
- 用自有 VRM 文件做 VTuber 风格角色

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L40: A text box is anonymous. A face is a brand. Perxona Connect Kit is the fastest way to put one on your AI: drop the
> L41: `<sv-presenter>` web component into any page, connect it to a Perxona chatbot or to the LLM you already use, and ca
> L121: const reply = await yourAgent(userMessage); // OpenAI, Claude, LangChain, your own backend…

## 星数曲线

```mermaid
xychart-beta
    title "XRSPACE-Inc/perxona-connect-kit 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-18", "2026-11-29", "2026-12-07"]
    y-axis "stars" 65 --> 74
    line [66, 70, 71, 72, 73, 73]
```

2026-11-07 66 → 2026-12-07 73（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c34173add5f7` · [字段定义](../../DATASET.md)*
