# prooflinedev/session-recorder-chrome-extension

⭐ 25 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/prooflinedev/session-recorder-chrome-extension) · [官网](https://proofline.sh/session-recorder-chrome-extension/) · 组织维护

**给 QA/开发团队录制浏览器 bug 并一键提交 GitHub issue 的 Chrome 扩展**

开源 Chrome 扩展，录制复现问题时的浏览器活动：点击、输入、导航、控制台消息、异常、网络请求与响应、截图与页面标注、可选的麦克风旁白与标签页视频。录制后生成含 issue 草稿与证据的报告，配置 GitHub token 后可一键建 issue。录制、标注与 ZIP 导出无需账号或 API key；AI 摘要与转录为可选功能，需自行配置 OpenAI、Anthropic、Google 或 OpenAI 兼容端点等服务，报告可按四档体积导出供编码 agent 使用。采用 AGPL-3.0-only 许可。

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

- 录制点击/网络/控制台/截图等浏览器证据并支持标注与语音旁白
- 生成 report.md 与 network.har 的 ZIP 导出，四档体积裁剪且不调用 LLM
- 可一键发布报告并在 GitHub 创建 issue，支持多仓库 token
- 录制与 ZIP 导出无需账号或 API key，AI 功能可选

## 适用场景

- 复现浏览器 bug 时录制证据并标注问题位置
- 把带截图与 HAR 的报告交给编码 agent 修复
- 一键将带证据的 bug 报告提交到 GitHub 仓库
- 用自有的 OpenAI/Anthropic key 生成 issue 摘要

## 场景标签

 · 领域:开发者工具/QA

## 证据(README 行号)

> L5: Session Recorder is a **free, open-source Chrome extension** for QA and product teams. It captures browser activity 
> L17: Recording, annotation and ZIP export work without an account or API key. Configure publishing and GitHub access onc

## 星数曲线

```mermaid
xychart-beta
    title "prooflinedev/session-recorder-chrome-extension 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-06", "2026-12-15", "2026-12-18", "2026-12-27"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-11-28 21 → 2026-12-27 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cd08242eba9d` · [字段定义](../../DATASET.md)*
