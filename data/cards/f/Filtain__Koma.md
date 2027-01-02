# Filtain/Koma

⭐ 14 · C++ · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Filtain/Koma) · 组织维护 · 中文 README

**面向摄影师的 macOS 物理胶片暗房调色软件，可由 AI Agent 操控**

Koma 是运行在 macOS（Apple Metal GPU）上的原生照片调色应用，通过 81 波段光谱模拟胶片曝光、显影与相纸印相过程重构照片色彩，并集成蒙版、修整、装裱与非破坏 SQLite 图库。软件向 AI Agent 开放 MCP、CLI 与零依赖 Python SDK 三种工具接口（共 16 个工具），附随 SKILL.md 暗房技能文件；软件本身无需任何模型密钥。桌面端精选 6 款胶片，引擎与 Agent 通道支持全部 35 款胶片配方。分发方式为 GitHub Releases 签名包下载或源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 原生开放 MCP / CLI / Python SDK 调色工具接口，无需模型密钥
- 81 波段（380–780nm）光谱胶片曝光模拟，引擎支持 35 款胶片配方
- 7 类局部蒙版含本机离线 Vision 主体识别与 CoreML 天空分割
- 预览返回量化画面诊断（直方图、OkLab 色偏、肤色占比等）供 AI 收敛参数

## 适用场景

- 在 macOS 上对 RAW 照片做胶片风格调色与精修
- 让 AI Agent 按参考图定量仿色并批量同步整组照片
- 本地图库管理胶片后期全流程并导出 16 位广色域 TIFF

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L17: > **Koma** 运行在 macOS（Apple Metal）上：它通过**严格模拟物理光学胶片暗房**来重构照片色彩；把日常胶片后期所需的修图、蒙版、装裱与图库功能完整集成在一个原生应用里；并且**原生面向主流 AI Age
> L63: Koma 原生面向主流 AI Agent（**Claude、Codex、Cursor、Antigravity** 等）开放标准化工具接口（**MCP — Model Context Protocol**、命令行 JSONL 与零依
> L82: 前往 **GitHub Releases** 下载最新签名包 `Koma-*-macOS-arm64.zip`，解压后打开 `Koma.app` 即可使用（需要 macOS 14.0+ / Apple Silicon）。

## 星数曲线

```mermaid
xychart-beta
    title "Filtain/Koma 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 14
    line [4, 5, 9, 10, 11, 12, 13, 13]
```

2026-12-25 4 → 2027-01-02 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d3d82cfd4717` · [字段定义](../../DATASET.md)*
