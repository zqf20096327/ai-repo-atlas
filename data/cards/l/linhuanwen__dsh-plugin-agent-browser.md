# linhuanwen/dsh-plugin-agent-browser

⭐ 13 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/linhuanwen/dsh-plugin-agent-browser) · [官网](https://github.com/linhuanwen/dsh-plugin-agent-browser/releases/latest) · 个人维护 · 中文 README

**给 DSH Agent 用的侧栏真浏览器插件：看得见、点得动、可接管**

DSH Desktop（Electron）侧边栏插件，提供 20 个 browser_* 工具让 agent 操作宿主内的 Electron <webview> 真浏览器：快照返回无障碍树+截图并带 ref 引用，支持点击、拖拽、表单批量填写、上传下载（可借用页面登录态）、整页截图带 sha256。依赖 webview 与浏览器租约，仅限 Windows/macOS 桌面端，Web 版不可用。区分后台搜索/协作浏览两种姿态，检测到 Cloudflare/reCAPTCHA 等验证页即停止并把控制权交还用户，密码框内容不进入模型上下文。安装通过对话内 plugin_manager 安装 tgz 包完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个 browser_* 工具：快照/点选/拖拽/表单填写/上传下载/时间线等
- 快照带 ref 与预算截断 cursor，支持多标签读并行与取消传播
- 检测到人机验证即停下交接，接管/交还带页面变化摘要
- 写动作按站点×会话粒度首次确认，落点痕迹与三态回执

## 适用场景

- 让 agent 抓取登录后或需 JS 渲染的页面内容并整理成表格
- 带登录态批量下载附件与报表并留证据（sha256）
- 验证码、歧义页面由人工接管处理后交还 agent 续跑

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: # DSH-Agent 侧边自动化操作浏览器
> L55: |宿主|**仅 DSH Desktop（Electron）**。面板依赖 `<webview>` 与 `globalThis.dshDesktop.browser` 租约，Web 版没有这两样|
> L84: |**快照带 `ref`**|`browser_snapshot` 把无障碍树 + 一张截图一起给模型，可交互元素都带 `[ref=eN]`，能算出稳定路径时还带 `[loc="css:…"]`；点击、输入、悬停直接用 ref/l

## 星数曲线

```mermaid
xychart-beta
    title "linhuanwen/dsh-plugin-agent-browser 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-14", "2026-12-30"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-01 11 → 2026-12-30 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e2706f16caee` · [字段定义](../../DATASET.md)*
