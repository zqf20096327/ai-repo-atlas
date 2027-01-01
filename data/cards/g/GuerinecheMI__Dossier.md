# GuerinecheMI/Dossier

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/GuerinecheMI/Dossier) · 个人维护

**本地运行的求职助手：匹配职位、定制简历并自动填写申请表**

以桌面应用或浏览器扩展形式运行的求职自动化工具：检索约 20 个求职网站及远程公司 careers 页面，按用户档案对职位打分并给出理由，基于 GitHub、LinkedIn PDF 或旧简历生成 PDF/Word 简历与求职信，并自动填写 Greenhouse、Lever、Ashby、Workable 等表单。AI 全部默认关闭且可选，无 AI 时仍可凭规则运行；数据全部保留在本地，无账号与订阅。Windows 提供安装包，Linux/macOS 需从源码运行；处于 beta 阶段（0.3），自动化测试仅在样例表单上进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 检索约 20 个求职站点与远程公司 careers 页面并给出 0-100 打分理由
- 从 GitHub/LinkedIn PDF/旧简历生成定制简历与求职信
- 自动填写 Greenhouse、Lever、Ashby、Workable 表单
- AI 可选（Chrome 内置 AI/Qwen3.5 2B 本地模型/Ollama/自建中继/API key），无 AI 也能用规则运行

## 适用场景

- 批量筛选远程职位并查看每个职位的匹配理由
- 针对具体职位生成定制简历与求职信
- 自动填写招聘网站申请表单，人工确认后提交
- 在本地离线环境下管理求职流程而不上传个人档案

## 场景标签

`AI 写作` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: Dossier runs on your own computer, as an app with a browser window of its own or as an extension in the browser you
> L30: - **Works without AI.** AI is optional, and you choose which one.
> L100: Computers differ, so every AI is optional and all of them are off at first. Without one, Dossier still finds jobs,

## 星数曲线

```mermaid
xychart-beta
    title "GuerinecheMI/Dossier 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `82f2c40f53ea` · [字段定义](../../DATASET.md)*
