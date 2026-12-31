# rk042/spritebranch-godot

⭐ 8 · GDScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/rk042/spritebranch-godot) · 个人维护

**Godot 内用 OpenAI 生成并管理 2D 游戏素材的插件**

面向 Godot 4.8 的编辑器插件：在编辑器内输入提示词生成 2D 游戏美术，保存每次尝试，支持从指定图片分支出变体、对比不同结果，并将选中的 PNG 复制为原生 Godot 纹理（可创建 Sprite2D，插件禁用后纹理仍可用）。生成需自行提供 OpenAI API key 并承担 prompt 精炼与图像生成的 API 计费；变体会把源图 PNG 发送给 OpenAI。本地数据存于 .spritebranch/ 目录。附带两个用该插件生成素材的演示游戏（Sunseed Glade、Solar Rush），可离线运行。仅在 Windows x86_64 + Godot 4.8 Standard + Compatibility 渲染器下验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Godot 编辑器内生成 2D 素材并保留全部历史尝试
- 变体与源图绑定，父图重试不影响变体关系
- 选中的 PNG 复制到 res://spritebranch_art/，禁用插件后纹理仍可用
- 附带两个用其生成素材的演示游戏（Sunseed Glade、Solar Rush）

## 适用场景

- 为 2D 游戏生成道具、角色、场景等素材
- 在同一素材上分支出多个风格变体并对比挑选
- 生成的素材直接作为 Godot 纹理用于场景

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: **Generate 2D game art inside Godot and keep every attempt.** SpriteBranch lets you branch from a specific image, co
> L17: 3. Open the **SpriteBranch** tab. Enter your OpenAI API key and press **Enter**. Right-click the canvas and choose 
> L61: - **API costs** — SpriteBranch is free. Generating artwork requires an internet connection, your own OpenAI API key

## 星数曲线

```mermaid
xychart-beta
    title "rk042/spritebranch-godot 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 9
    line [6, 8, 8]
```

2026-12-28 6 → 2026-12-31 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f4e71b93bf0f` · [字段定义](../../DATASET.md)*
