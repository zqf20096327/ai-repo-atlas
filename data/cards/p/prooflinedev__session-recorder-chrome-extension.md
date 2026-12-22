# prooflinedev/session-recorder-chrome-extension

⭐ 25 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/prooflinedev/session-recorder-chrome-extension) · [官网](https://proofline.sh/session-recorder-chrome-extension/) · 组织维护

**面向 QA/产品团队的浏览器 bug 录制 Chrome 扩展**

Chrome 扩展，录制复现 bug 过程中的点击、输入、控制台、网络请求与截图，支持页面标注、麦克风叙述与录屏，生成含 issue 草稿的报告并一键创建 GitHub issue。录制、标注与 ZIP 导出无需账号或 API key；AI 摘要与语音转写为可选功能，需自行配置 OpenAI/Anthropic/Google 或 Deepgram 等服务，也可接入 Proofline 托管服务。导出报告可直接交给编码 agent 处理。许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录制点击/控制台/网络/截图并生成含证据的 GitHub issue 报告
- ZIP 导出四种压缩级别（Full/Standard/Compact/Minimal）适配模型上下文
- AI 摘要可选，支持自配 OpenAI/Anthropic/Google 或 OpenAI 兼容端点
- 录制与导出无需账号或 API key，支持凭据脱敏

## 适用场景

- QA 团队录制 bug 并附证据直接建 GitHub issue
- 把导出的 report.md 交给编码 agent 复现与修复
- 用 HAR 文件在 DevTools/Charles 中回放网络请求

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Session Recorder is a **free, open-source Chrome extension** for QA and product teams. It captures browser activity 
> L17: Recording, annotation and ZIP export work without an account or API key. Configure publishing and GitHub access onc
> L34: The extension supports your own accounts and API keys. **Settings → Services** chooses which service handles AI, re

## 星数曲线

```mermaid
xychart-beta
    title "prooflinedev/session-recorder-chrome-extension 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-29", "2026-12-06", "2026-12-15", "2026-12-18", "2026-12-22"]
    y-axis "stars" 19 --> 26
    line [20, 21, 22, 23, 24, 25, 25]
```

2026-11-23 20 → 2026-12-22 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6233aec93708` · [字段定义](../../DATASET.md)*
