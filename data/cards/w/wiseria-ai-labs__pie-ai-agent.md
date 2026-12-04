# wiseria-ai-labs/pie-ai-agent

⭐ 98 · TypeScript · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/wiseria-ai-labs/pie-ai-agent) · [官网](https://pie.chat) · 组织维护 · 中文 README

**开源 Chrome 侧边栏浏览器 AI 代理：代你操作网页完成任务**

Pie 是 Chrome/Chromium 浏览器的 Manifest V3 扩展，以侧边栏形式运行：用自然语言描述任务后，它规划步骤并代为读取页面与 PDF、点击输入、切换标签页、跨标签汇总信息、填写表单、将页面数据导出为 CSV。支持把常用任务保存为可复用的 /command（Skills）、定时运行任务，可选安装 Pie Link 伴随程序以运行本地脚本并移交任务给本地 AI 编码工具。模型接入采用 BYOK（11 家服务商，密钥本机加密）或官方订阅；无遥测，不接受外部 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 侧边栏代理读取页面与 PDF、填表、跨标签汇总、导出 CSV
- BYOK 支持 11 家服务商，密钥本机加密、无遥测
- Skills：录制或手写可复用 /command，支持定时后台任务
- Pie Link 伴随程序可运行本地脚本并移交 Claude Code/Codex/Cursor

## 适用场景

- 让 AI 代我填表、比价、汇总多个打开的标签页
- 把网页表格数据抽取导出成文件
- 把重复性网页操作录制成可复用的技能定时执行

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Pie is a free, open-source AI browser agent for Chrome. It lives in the side panel and does tasks for you: reads pa
> L70: - **Bring your own key (BYOK).** Paste an API key from any provider below.
> L77: Supported BYOK providers: **Anthropic Claude · OpenAI · Google Gemini ·

## 星数曲线

```mermaid
xychart-beta
    title "wiseria-ai-labs/pie-ai-agent 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04"]
    y-axis "stars" 86 --> 99
    line [90, 91, 87, 93, 94, 95, 96, 97, 98, 98]
```

2026-11-01 90 → 2026-12-04 98（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `fb3443ab4b63` · [字段定义](../../DATASET.md)*
