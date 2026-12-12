# mansur54321/KSTU-AI

⭐ 11 · JavaScript · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/mansur54321/KSTU-AI) · 个人维护

**哈萨克高校在线测试的 Chrome 扩展，用 Gemini API 答题**

面向哈萨克斯坦高校 Platonus、Univer、Moodle 测试系统的 Chrome 扩展（Manifest V3），调用 Google Gemini API 分析问题与图片并给出答案与解释，支持单选/多选规则、拖拽题与图表视觉识别，多模型自动切换，快捷键控制整卷/单题作答，完成后可与 Platonus 成绩报告核对并共享服务器缓存。界面伪装为广告拦截器，含解除文本选择/右键限制的功能。安装方式为下载 release 后在 Chrome 开发者模式下加载未打包目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动识别 Platonus/Univer/Moodle 系统并应用对应算法
- Vision 分析识别题目中的图表与图片
- 多 Gemini 模型在 503/429 或限额时自动切换
- 服务器端答案缓存与 Platonus 成绩核对机制

## 适用场景

- 在 Platonus/Univer/Moodle 页面用 Alt+S 一键解答整份测试
- 解答含图片、图表或拖拽交互的测试题
- 答题后对照成绩报告核验已确认的答案

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Расширение для Chrome, которое помогает проходить онлайн-тесты, оставаясь полностью незаметным. Использует **Google 
> L45: * **Multi-Model System:** Gemini 4 Hydrogen (`gemini-4-hydrogen`) и Gemini 3.5 Flash-Lite с авто-переключением при 
> L63: * **Fast режим в Platonus:** При включённых «Pro ключ» и «Fast режим» текущий и два следующих вопроса решаются пара

## 星数曲线

```mermaid
xychart-beta
    title "mansur54321/KSTU-AI 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-04 10 → 2026-12-12 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `52ae3e29e4c3` · [字段定义](../../DATASET.md)*
