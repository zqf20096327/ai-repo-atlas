# EqualifyEverything/equalify-iris

⭐ 18 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/EqualifyEverything/equalify-iris) · [官网](https://philosophers.group/iris-beyond-solving-blindness/) · 组织维护

**面向内容发布者的 PDF 转无障碍 HTML 转换服务**

Iris 将 PDF 逐页交给视觉模型读取，生成符合 WCAG 2.2 AA 的单个无障碍 HTML 文档；随后由 reader 和 copy editor 两个 agent 复查全文并修正问题，可选的 iris-pdf 组件可将 HTML 回写为带标签的 PDF。输出仅含内容不含 CSS，样式留给 WordPress 插件、Drupal 模块等下游工具。单机即可运行（Node.js 24.15+），配置中设定模型提供商、数据库（SQLite）与本地文件存储，提供浏览器界面、REST API 与命令行转换三种使用方式。会话无用户隔离，可用 api_token 控制 API 访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视觉模型逐页读取 PDF，多 agent（reader/copy editor）复核生成 WCAG 2.2 AA HTML
- 可选 iris-pdf 组件将 HTML 回写为带标签 PDF
- 提供浏览器界面、REST API（openapi.yaml）与 npm run convert 命令行
- 运行时记录 agent 改进建议并自动汇总为 GitHub issue，合并的 agent 进入共享 agents/ 库

## 适用场景

- 把既有 PDF 文档批量转换为无障碍网页内容
- 为 WordPress/Drupal 站点提供无障碍内容源
- 自托管部署中通过 API 集成文档转换流程

## 场景标签

`多智能体` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L3: Iris turns the pages of a PDF into one accessible HTML document that meets WCAG 2.2 AA. A vision
> L4: model reads each page, using prompts anyone can improve. Then a reader and a copy editor review the
> L12: - **Content only.** No CSS and no visual layout: a two-column page becomes linear, semantic HTML.

## 星数曲线

```mermaid
xychart-beta
    title "EqualifyEverything/equalify-iris 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-04 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `143c1aea866c` · [字段定义](../../DATASET.md)*
