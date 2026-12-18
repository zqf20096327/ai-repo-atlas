# ggoggam/vitre

⭐ 60 · Kotlin · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ggoggam/vitre) · [官网](https://javadoc.io/doc/dev.ggoggam.vitre/vitre-core/latest/index.html) · 个人维护

**Kotlin 多平台内嵌 WebView 页面自动化库**

面向 Kotlin Multiplatform 的 WebView 自动化库：以声明式步骤列表（Navigate/WaitFor/Click/Extract/ExtractRows 等）描述对页面的操作，在 Android、iOS、桌面的内嵌 WebView 中运行，可从应用、测试或经 MCP/Koog 接入的 LLM agent 调用。元素寻址支持 CSS、XPath 与快照句柄；提供双向 postMessage 桥、类型化载荷、cookie 读写，以及最多四路并发的 WebView lane 池。Web 平台明确声明不在支持范围。通过 GitHub Packages 或 Maven Central（≤0.3.1）以 Gradle 依赖分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式步骤词汇在 Kotlin DSL、Compose composable、MCP 工具、Koog 工具四种形态共享同一语义
- ExtractRows 逐行解析生成 JSON 记录，forEach 可对每条结果继续进入子页面
- 双向 postMessage 收件箱带类型化载荷，消息先到不丢失
- lane 池支持最多四个站点同时驱动，WebView 线程调用全序化

## 适用场景

- 在移动应用内读取/抓取第三方网页内容
- 在多平台测试中运行页面工作流
- 让 LLM agent 经 MCP 操作内嵌页面
- 自有 H5 页面与原生端经桥通信（混合应用）

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4: steps, then run it inside an embedded WebView on Android, iOS and the desktop: from your app, from
> L20: drop into a screen, and, for an agent that has never seen the page, as MCP tools or as Koog tools.
> L64: > **Web is out of scope as a target.** Browser CORS rules make a general-purpose web automation

## 星数曲线

```mermaid
xychart-beta
    title "ggoggam/vitre 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-18"]
    y-axis "stars" 57 --> 68
    line [67, 62, 60, 59, 58, 59, 60, 60]
```

2026-11-19 67 → 2026-12-18 60（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7a5e14f4a56e` · [字段定义](../../DATASET.md)*
