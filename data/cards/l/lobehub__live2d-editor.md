# lobehub/live2d-editor

⭐ 108 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lobehub/live2d-editor) · [官网](https://live2d.lobehub.com/) · 组织维护

**浏览器中将单张角色立绘转为 Live2D 风格动画模型**

基于 WebGL2 的浏览器端编辑器：上传 PNG/JPG 立绘后自动切分图层、构建网格、绑定变形器与弹簧物理，实现呼吸、眨眼、头部转动与发丝摆动，全程在本地运行且无需 Cubism SDK 或后端。支持分层 PNG/ZIP 导入、JSON 与 PNG 贴图包导出、八种表情与五口型；可选接入图像模型做更细的图层切分。以源码仓库和 @lobehub/live2d-editor npm 包两种形式提供，需 Node.js 20+ 与支持 WebGL2 的浏览器；不输出 .moc3 等 Cubism 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张立绘在浏览器内完成切分、网格、绑定与物理，无需 Cubism SDK 与 API key
- 分层眼睛/口型/眉/八种表情，发丝与裙摆等基于弹簧链物理
- 导入分层 PNG/ZIP，导出自有格式 rig.json 与 PNG 部件包
- 可选通过 Gemini API 或 coding agent 工作流做 AI 图层切分

## 适用场景

- 把一张动漫风格立绘快速做成可动的 Live2D 风格角色
- 在浏览器中调整切分框、物理与表情参数后导出分层素材
- 将编辑器以 npm 包嵌入自己的应用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Upload a character illustration, split it into layers, and watch it breathe, blink, turn its head and sway its hair 
> L136: ## 🤖 AI-Powered Layer Splitting
> L154: The studio can also call an image model from the browser: in **Split result**, enter a Google Gemini API key. Any 

## 星数曲线

```mermaid
xychart-beta
    title "lobehub/live2d-editor 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 96 --> 109
    line [97, 98, 99, 101, 107, 108, 108]
```

2026-12-24 97 → 2027-01-02 108（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5d3e5c1dd1fe` · [字段定义](../../DATASET.md)*
