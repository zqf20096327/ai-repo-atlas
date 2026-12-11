# Khan1321B52/SlideSOS

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Khan1321B52/SlideSOS) · 个人维护 · 中文 README

**给被点名学生的浏览器扩展：按课件生成应急口头回答**

零后端的浏览器扩展（Chrome/Edge/Brave MV3 与 Firefox MV2），面向课堂被点名场景：拖入 PDF/PPTX/PPT 后本地解析课件文字、表格、SmartArt 节点、内嵌图片与讲稿备注，结合整份课件上下文调用用户自配的大模型接口，生成可照着念的应急回答、预测点名题、框选图表局部问答。内置 4 套课堂预设，支持无 Key JSON 分享预设。PDF 渲染基于 PDF.js；旧版 PPT 用内置 OLE2 解析器；Windows 可选装本地助手借助 LibreOffice 转 PDF 查看。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生解析 PDF/PPTX/旧版 PPT 三种格式，自动提取讲稿备注并注入上下文
- 一键救急回答本页（Shift+P）与预测点名题功能
- 框选图表/局部公式出应急回答，划词浮条翻译与回答
- 4 套课堂预设支持无 API Key JSON 分享导入

## 适用场景

- 上课被点名时快速生成可口头念出的回答
- 被要求讲解流程图/架构图时框选局部提问
- 提前扫描课件中的思考题并准备话术
- 班级群共享针对某位老师的提示词预设

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L10: > **English Summary:** *SlideSOS* is a zero-backend browser extension (Chrome / Edge / Brave MV3 + Firefox MV2) bui
> L43: - **主流国内大模型开箱即用 + 一键测试连接**

## 星数曲线

```mermaid
xychart-beta
    title "Khan1321B52/SlideSOS 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a438e205f3c2` · [字段定义](../../DATASET.md)*
