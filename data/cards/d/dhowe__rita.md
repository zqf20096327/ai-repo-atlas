# dhowe/rita

⭐ 77 · Python · 推送 2026-11-04 · [GitHub](https://github.com/dhowe/rita) · [官网](https://rednoise.org/rita) · 组织维护

**给开发者的生成式自然语言工具库，含 JS/Java/Python 三实现**

RiTa 提供生成式自然语言的工具集，以 JavaScript、Java、Python 三种实现共享同一套 API 与词典（shared/rita_dict.json）。JS 版输出 ESM/CJS/IIFE 三种构建产物，Java 版可打包为 Processing 库，Python 版发布于 PyPI 且为纯 Python 无运行时依赖。README 主要面向贡献者，覆盖构建、测试、文档生成、CI（Node 18-22/JDK 17/Python 3.10-3.13）与版本发布流程。标注为 100% ai-free，即不依赖 AI 模型或服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种语言实现共享同一 lexicon 与 API
- JS 构建输出 ESM/CJS/IIFE 浏览器可用包
- Python 包纯实现、零运行时依赖，词典随 wheel 分发
- 发布脚本 release.sh 一条命令完成 npm/PyPI/GitHub release

## 适用场景

- 在创意编程/生成艺术项目中做文本生成与文本分析
- 在浏览器端使用生成式文本工具（IIFE 包）
- 作为 Processing 库在 Java 环境中调用

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: ## RiTa: tools for generative natural language
> L14: ## JavaScript (`js/`)
> L49: Install the published package from PyPI (import name `rita`):
> L65: The package is pure Python with no runtime dependencies. The rita dictionary ships

## 星数曲线

```mermaid
xychart-beta
    title "dhowe/rita 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-20", "2026-11-30", "2026-12-02"]
    y-axis "stars" 71 --> 78
    line [73, 72, 73, 74, 75, 76, 77, 77]
```

2026-10-30 73 → 2026-12-02 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `87c1163bb158` · [字段定义](../../DATASET.md)*
