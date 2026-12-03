# zhuliu127/TeaEggPet

⭐ 3 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/zhuliu127/TeaEggPet) · 个人维护 · 中文 README

**Windows 桌面宠物：日程驱动陪伴，本地/云端生图自拍**

基于 dsh-pet-indesktop（PySide6 桌宠，MIT）的 Windows 绿色包，解压双击即可运行、启动不联网。在宿主之上新增陪伴扩展：按全局快捷键出门溜达并生成自拍、用大模型生成每日日程并注入对话上下文、四类生图素材库与日程联动、GPT-SoVITS 本地语音与 edge-tts 在线语音、四层记忆与主动对话。生图支持云端 API 与本地 ComfyUI（Qwen-Image 2.1 图生图）两条通道；宿主本体含识屏问答、文件解读等 AI 对话功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 出门溜达后按当前日程生成自拍照片卡，可换素材重拍
- 每日日程由大模型生成并与素材库联动，注入聊天上下文
- 本地 ComfyUI 通道：Qwen-Image 2.1 图生图、多图参考、不出网
- 本地语音 GPT-SoVITS v2Pro，在线 edge-tts，固定台词缓存

## 适用场景

- 桌面上养一只按日程生活的陪伴型桌宠
- 用本地 ComfyUI 出自拍图，数据不出网
- 给自定义角色配置人设、声音与素材库

## 场景标签

`图像生成` `语音合成` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: 她在原项目 dsh-pet-indesktop（PySide6 桌宠，MIT）之上
> L18: 加了一个独立包 `pet/companion/`，也就是下面的「陪伴扩展」：**过自己的日子、出门溜达、回来发照片、
> L47: |**本地 ComfyUI 通道**|Qwen-Image 2.1 图生图、多图参考；不用 Key、不出网。可扫描本地模型、一键启动|

## 星数曲线

```mermaid
xychart-beta
    title "zhuliu127/TeaEggPet 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-03 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a26b0749a46c` · [字段定义](../../DATASET.md)*
