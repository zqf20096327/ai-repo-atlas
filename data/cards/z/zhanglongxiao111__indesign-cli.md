# zhanglongxiao111/indesign-cli

⭐ 70 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/zhanglongxiao111/indesign-cli) · [官网](https://github.com/zhanglongxiao111/indesign-cli/releases/latest) · 个人维护 · 中文 README

**给 AI Agent 提供 InDesign 自动化能力的命令行工具**

indesign-cli 把 Adobe InDesign 的自动化能力包装为 Agent 友好的 CLI：固定包含 150 个工具，覆盖文档、页面、文本、样式、导出、Book、模板槽位与 JSX 脚本执行等，输出紧凑单行 JSON 并统一错误码。通过 tool domains/search/schema 按需加载工具说明以节省 token 上下文；支持项目级插件（如 html-indesign 域）与导出产物验证。仅支持 Windows，要求本机装有 Adobe InDesign 桌面版并与其在同一用户会话；面向想让 Agent 自动操作 InDesign 的开发者与团队，非人类手动排版工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150 个固定工具覆盖文档、样式、导出、Book、模板槽位等域
- tool domains/search/schema 按需加载工具说明，输出紧凑 JSON 省 token
- 统一 JSON envelope 错误码与 export verify 导出物验证
- Windows 离线 Setup 打包 Node/winax/HTML 插件，免装 npm 免编译

## 适用场景

- 让 AI Agent 自动生成画册、汇报、品牌手册等 InDesign 文档
- 把 HTML/JSON/模板转换为 InDesign 排版
- 脚本化验证 PDF/IDML 等真实导出产物

## 场景标签

`工作流自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: 让 AI Agent 直接操作 Adobe InDesign 的命令行工具。
> L7: `indesign-cli` 把 InDesign 的自动化能力包装成 Agent 友好的 CLI：Agent 可以查询工具、执行 JSX 脚本、调用排版能力、验证导出文件，并按需配合项目级 Skill 使用。
> L11: 如果你正在做 **AI 生成画册、建筑汇报、品牌手册、版式模板、HTML 转 InDesign** 这类项目，它可以让 Agent 不再靠“猜坐标”和“手搓脚本”工作，而是通过稳定的命令和结构化返回值操作真实 InDesign。

## 星数曲线

```mermaid
xychart-beta
    title "zhanglongxiao111/indesign-cli 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 59 --> 71
    line [60, 61, 62, 63, 64, 66, 67, 68, 69, 70, 70]
```

2026-11-25 60 → 2026-12-24 70（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5ef4b88f64df` · [字段定义](../../DATASET.md)*
