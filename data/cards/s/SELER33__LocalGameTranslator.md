# SELER33/LocalGameTranslator

⭐ 3 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/SELER33/LocalGameTranslator) · 个人维护 · 中文 README

**单文件本地离线游戏翻译工具，双击即展开整套装机**

以单个 23MB EXE 就地展开的本地游戏翻译工作站：自动检测显卡并拉取加速组件与内置翻译模型 HY-MT1.5-1.8B，全部推理在本机离线完成，无云端审查与调用费用。支持 Ren'Py、RPG Maker、Unity 等引擎的提取-翻译-打补丁一条龙流程，完整兼容 MTool 的 ManualTransFile.json 格式；提供断点续传、术语表、增量翻译与白名单卸载。硬件要求按档位区分：NVIDIA ≥6GB 显存用 Q8_0 模型，AMD/Intel/纯 CPU 走 Vulkan 与 Q4_K_M 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件就地展开，全部模型与组件自包含在所在文件夹，零系统残留
- 内置 HY-MT1.5-1.8B 模型，100% 本地离线翻译，无审查无拒答
- 兼容 MTool 的 ManualTransFile.json 格式，可导出回填
- 支持 Ren'Py/RPG Maker/TyranoBuilder/Unity 等多引擎提取与无损补丁

## 适用场景

- 离线翻译日文/英文游戏文本且不想内容被审查
- 衔接 MTool 导出的 JSON 做本地高速翻译再回填
- 游戏更新后增量复用旧译文只翻新增内容
- 通过术语表固定人名地名保持全文称呼统一

## 场景标签

 · 领域:游戏工具/本地翻译

## 证据(README 行号)

> L7: > **一个 23 MB 的独立 EXE，放进任意空文件夹双击即可“像基地车一样就地展开”整套本地翻译工作站。**
> L15:  默认内置专用翻译模型 `HY-MT1.5-1.8B`，100% 运行在本机硬件上：

## 星数曲线

```mermaid
xychart-beta
    title "SELER33/LocalGameTranslator 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8747fc14569f` · [字段定义](../../DATASET.md)*
