# ashafizullah/klikdesign

⭐ 17 · TypeScript · MIT · 推送 2026-11-08 · [GitHub](https://github.com/ashafizullah/klikdesign) · 个人维护 · 中文 README

**给设计师/开发者的桌面 AI 海报编辑器：提示词生成后画布精修**

基于 Tauri 2 + React（Rust 后端）的开源桌面海报编辑器：输入海报用途、文案与风格描述后由 AI 选配色与字体并完成排版，可在画布上拖拽/旋转/多选/图层管理，或通过对话逐条修改并支持撤销；可关联产品代码仓库只读提取品牌信息（名称、标语、Tailwind/CSS 配色、logo）。支持导出 PNG/JPG/PDF/SVG、多尺寸模板、本地自动保存与签名自动更新，界面提供英文与印尼语。需自备聊天模型 API key，密钥存于系统钥匙串，无账号与遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示词生成海报并支持对话式迭代修改（每次请求一个撤销步骤）
- 从项目代码库只读沙盒提取品牌信息生成设计，不读取 .env/.git
- 本地 MCP 服务器，可被 Claude Code、Codex 等 agent 驱动编辑与导出
- macOS/Windows/Linux 安装包，签名与公证，应用内自动更新

## 适用场景

- 为活动或产品发布快速生成海报再手动精修
- 基于自己项目的代码库与品牌资产出宣传图
- 用本地编码 agent 批量驱动设计与导出

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  A free, open-source poster editor for the desktop. Describe a poster and the AI lays it out; refine it on the canva
> L21: - **Prompt → poster**: describe what the poster is for, the key text and the mood; the AI picks a palette and fonts
> L28: - **Bring your own model**: Anthropic or any OpenAI-compatible API; keys are stored in the OS keychain

## 星数曲线

```mermaid
xychart-beta
    title "ashafizullah/klikdesign 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2f1c9e25857a` · [字段定义](../../DATASET.md)*
