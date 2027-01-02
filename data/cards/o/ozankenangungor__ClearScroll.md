# ozankenangungor/ClearScroll

⭐ 179 · TypeScript · ISC · 推送 2026-12-07 · [GitHub](https://github.com/ozankenangungor/ClearScroll) · [官网](https://chromewebstore.google.com/detail/clearscroll/imngnmadkcegefgdncacgogpipgbadaj) · 个人维护

**浏览器扩展：在本地按语义过滤网页文本，隐私优先**

Chrome 扩展（Manifest V3），让用户配置不希望看到的主题（如 cryptocurrency），由本地运行的 all-MiniLM-L6-v2 句子编码器按语义而非关键词匹配网页文本，命中的文本与内容卡以可逆模糊方式呈现，支持键盘/鼠标展开、暂停与站点排除。推理用 Rust/Burn 编译到 WebAssembly，在兼容设备上经 WebGPU 加速并有 CPU 回退，无需账号或外部 AI 推理服务。已发布 0.4.0 版本仅支持文本过滤，不支持图像/音视频分类，语义过滤为英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语义匹配，无需外部 AI 推理服务或账号
- Rust/Burn 编译到 WebAssembly，WebGPU 加速带 CPU 回退
- 模糊可逆：点击或键盘可展开被隐藏内容
- 全局暂停/恢复与按站点排除

## 适用场景

- 浏览时隐藏自己不想看到的话题相关内容
- 减少剧透或干扰信息的出现
- 在不上传网页文本的前提下做内容过滤

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11: ClearScroll helps you see less of topics you choose while browsing. A compact sentence encoder runs locally in the 
> L34: ClearScroll uses TypeScript for the extension and Rust/Burn compiled to WebAssembly for inference. Its all-MiniLM-L
> L43: The offscreen document shares a loaded model across tabs and isolates inference from webpage CSPs. The host uses em

## 星数曲线

```mermaid
xychart-beta
    title "ozankenangungor/ClearScroll 星数(近 19 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 137 --> 178
    line [140, 141, 145, 146, 145, 151, 152, 155, 158, 161, 163, 162, 164, 166, 169, 170, 174, 175, 175]
```

2026-12-06 140 → 2027-01-02 175（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2786a8a5411e` · [字段定义](../../DATASET.md)*
