# nanassound/mnft

⭐ 48 · Elixir · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/nanassound/mnft) · [官网](https://www.nanas.build) · 组织维护

**用自然语言生成 CAD 模型的 Elixir 工具，输出 STL/STEP**

mnft 是一个 Text-to-CAD 工具链：用户以自然语言描述零件，语言模型编写 build123d/OpenSCAD 等 CAD 代码，由带静态检查、资源限制与超时终止的执行引擎运行，生成 STL、STEP 文件及浏览器内 3D 预览。核心以 Elixir 实现，支持可插拔引擎（build123d/OpenSCAD/smlibpy/OCEx）与可插拔存储，LLM 采用 BYO-key 多 Provider 配置。可用本地源码、Docker 镜像或编译为 WASM 在浏览器运行。README 提醒引擎执行模型生成的代码并非沙箱，需自行隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言→LLM 生成 CAD 代码→STL/STEP/GLB 输出
- 四种可插拔 CAD 引擎（build123d、OpenSCAD、smlibpy、OCEx）
- BYO-key 多 Provider LLM 配置，Provider/模型仅改环境变量
- 受限解释器、内存/CPU 限制与时钟终止的代码执行防护
- 支持源码、Docker 与 WASM 浏览器三种运行方式

## 适用场景

- 用自然语言描述零件，生成可下载的 STL/STEP 交给机加工
- 从数据手册 URL 或照片出发建模连接器等元件
- 在浏览器中无服务器体验 prompt-to-CAD 流程
- 以 mnft_cad 为核心库嵌入自己的应用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L17: the manual labour to something else. You describe a part in plain language.
> L18: A language model writes CAD code. A guarded engine runs it, and you get an
> L19: STL, a STEP file, and a 3D preview you can turn around in your browser.

## 星数曲线

```mermaid
xychart-beta
    title "nanassound/mnft 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 30 --> 49
    line [34, 35, 37, 38, 31, 40, 41, 42, 47, 48, 48]
```

2026-10-29 34 → 2026-12-01 48（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `f97549b5901b` · [字段定义](../../DATASET.md)*
