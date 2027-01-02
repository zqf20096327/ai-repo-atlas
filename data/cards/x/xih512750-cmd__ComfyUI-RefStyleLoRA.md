# xih512750-cmd/ComfyUI-RefStyleLoRA

⭐ 28 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/xih512750-cmd/ComfyUI-RefStyleLoRA) · 个人维护 · 中文 README

**ComfyUI 多底模参考图画风识别与 LoRA 管理插件**

以 ComfyUI 自定义节点与侧边栏面板形式运行的参考图创作工具：通过在线视觉 API 对参考图做六维画风拆解，扫描本地 LoRA 库并按底模（Krea 2 / NAI / Flux / SDXL 等 11 类预设）分库隔离，输出 LoRA 挂载方案与对应底模格式的提示词，一键写入画布。附带 Civitai 一键下载入库与 AI 补档、成图与参考图对比质检、多图解耦混搭、136 位内置角色库与 72 套离线风格走廊。视觉识别依赖外部 API Key，本体不加载额外视觉模型、不占显存；自 v1.5.0 起采用 PolyForm Strict 许可，个人免费、禁止商用与二次分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在线视觉 API 六维画风拆解与三级角色识别，0 显存占用
- 11 类底模分库隔离，张量键指纹识别裸 .safetensors 文件
- Civitai 一键下载入库 + AI 补档，成图质检自动精修闭环
- 136 位双档位内置角色库与 72 套纯离线风格走廊

## 适用场景

- 给 ComfyUI 出图流程自动匹配参考图画风的 LoRA 与提示词
- 本地 LoRA 库太大时按底模分类管理并防串库
- 从 Civitai 检索并一键下载适配当前底模的风格与角色 LoRA
- 出图后对比参考图找差距并自动生成精修提示词

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: > **纯在线轻量架构 · 免装额外模型 · 0 显存占用 · ComfyUI 多底模参考图创作闭环工作台**：支持 **🏛️ 大屏风格走廊（72 套精选实战大片 0 API 纯离线冷启动 + ⭐ 收藏本地图）** · **Kre
> L34: - **主流视觉 API 即插即用**：默认推荐 **DeepSeek 官方（`deepseek-flash`，高度思考模式）**，同时内置 **Google Gemini 官方（`gemini-2.5-flash` / `pro
> L75: pip install -r requirements.txt

## 星数曲线

```mermaid
xychart-beta
    title "xih512750-cmd/ComfyUI-RefStyleLoRA 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 27
    line [10, 21, 25, 26, 26]
```

2026-12-28 10 → 2027-01-02 26（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cbec7d7e42b0` · [字段定义](../../DATASET.md)*
