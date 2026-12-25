# hellenic-development/figma-extractor

⭐ 18 · Go · BSD-3-Clause · 推送 2026-12-01 · [GitHub](https://github.com/hellenic-development/figma-extractor) · [官网](https://hellenic.dev) · 组织维护

**给开发者的 CLI/Go 库：把 Figma 设计提取为供 AI 编码助手使用的 markdown**

通过 Figma REST API 读取 Figma 文件，输出设计令牌（含命名样式及所有原始值与使用频次）、组件及其变体、逐层树（尺寸/自动布局/填充/渐变/边框/阴影等）、帧截图与 SVG 图标，以及页面-帧大纲。以 CLI 和 Go 库两种形式提供，输出确定性（无时间戳、不依赖 map 顺序）。围绕 Figma API 配额设计：按帧请求、限流等待与错误回报。不读取 Figma 变量（Enterprise 端点限制），矢量路径仅导出为 SVG。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提取命名设计令牌与全部原始值、组件及变体、逐层树与文本样式运行
- 导出帧截图、原始照片与 SVG 图标
- 围绕 Figma API 限额设计：按帧请求、限流等待与错误回报
- 可作为 Go 库使用，提供独立 figma.Client 与可测试的本地测试服务器

## 适用场景

- 为 AI 编码助手生成含设计令牌与布局细节的实现规格文档
- 先列出文件大纲再按帧 id 提取所需设计
- 在 Go 项目中以库形式集成 Figma 设计数据读取

## 场景标签

 · 领域:开发工具/设计工程

## 证据(README 行号)

> L3: Reads a Figma file through the Figma REST API and writes its design as markdown that an AI coding assistant can buil
> L5: It is a command-line tool and a Go library. The library is what Plexon uses for its Figma tool.

## 星数曲线

```mermaid
xychart-beta
    title "hellenic-development/figma-extractor 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3c1e71844a73` · [字段定义](../../DATASET.md)*
