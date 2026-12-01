---
name: godot-pixel-pipeline
description: >-
  搭建或检查 Godot 4.x 像素贴图工程时使用，覆盖 2D、低模 3D、2.5D FPS 和
  HD-2D / Y 排序俯视。约定最近邻过滤、无损且无 mipmap 的导入、统一像素密度，
  以及 Sprite3D 广告牌。写 .gdshader 用 godot-shaders，写瓦片关卡用 godot-tilemap，
  专查整数缩放和子像素抖动用 pixel-perfect。
---

# Godot 像素与 2.5D 贴图管线

本文件是给 Grok Build 用的约定摘要。上游还附带 Python 批处理和若干子技能，那些脚本没有放进本仓库；不要假设本地存在 `godot_pixel_tool.py` 或现成着色器文件。

## 何时使用

- 新建 Godot 4.3+ 像素项目，或画面发糊、色块错乱、Sprite3D 排序闪烁时，先查项目设置和导入，再改玩法代码。
- 确定根节点和像素从哪一层来：
  - 纯 2D：根节点用 `Node2D`。像素感来自画布过滤和拉伸。
  - 低模 3D：根节点用 `Node3D`。像素感来自材质过滤和纹素密度。
  - 2.5D FPS：`Node3D` 加 `CanvasLayer`，用 `Sprite3D` 广告牌和低分辨率 `SubViewport`。
  - 2.5D 俯视 / HD-2D：2D 侧开 Y 排序，或用 3D 里的 `Sprite3D`。脚底作为轴心。

## 关键约定

1. 全项目锁一份调色板，大约 16 到 64 色。像素图只出 PNG，不用有损 JPG。
2. 只选一个像素密度（例如 16、32 或 48），角色、瓦片和特效不要混用。2D 相机缩放用同一整数；3D / `Sprite3D` 的 `pixel_size` 取该密度的倒数（32 对应 0.03125）。墙面纹素大小等于网格长度除以贴图像素边长。
3. 每一层都用最近邻，不要只改一个地方：
   - 项目：`rendering/textures/canvas_textures/default_texture_filter = 0`
   - 材质：`BaseMaterial3D.texture_filter` 设为 Nearest
   - 着色器采样器：`filter_nearest`，颜色贴图加 `source_color`
4. 2D 拉伸用 `canvas_items`，缩放模式用 `integer`。这和 `pixel-perfect` 摘要里的 `viewport` 拉伸不是同一档设置，一个项目里选定一种，不要两套相机缩放叠在一起。
5. 导入保持无损（`compress/mode=0`）、关闭 mipmap。3D 检测若把贴图重新压成块状压缩，把 `detect_3d/compress_to` 保持为 0。
6. `Sprite3D` 要硬边透明时把 Alpha Cut 设为 Discard。混合透明容易 z-fighting。2.5D FPS 打开 Billboard；俯视 HD-2D 用 Fixed Y，轴心放在脚底。
7. 相机落在整数像素上。窗口不要用小数倍拉伸。HD-2D 若要 PS1 感，顶点吸附网格应对齐低分辨率视口高度，仿射贴图和色阶量化是风格选项，不是默认必须。

## 注意事项

- 发糊：先看项目默认过滤是不是线性，以及材质是否仍带 mipmap。
- 贴图变成脏块：多半是显存压缩导入，改回无损。
- 放进 3D 后贴图突然坏掉：检查 Godot 的 Detect 3D 是否重新导入。
- 平移时像素宽度忽胖忽瘦：缩放模式不是整数倍。
- 子像素抖动：打开 2D 像素吸附，或在相机脚本里把绘制坐标取整。细节见 `pixel-perfect`。
- 上游摘要核对的是 Godot 4.x（管线说明面向 4.3+）。引擎小版本差异以项目里实际的 `project.godot` 为准。

## 来源

原创摘要，不是上游正文的副本。

- 上游 SKILL.md：https://github.com/mulosbron/game-dev-skills/blob/main/skills/godot-pixel-pipeline/SKILL.md
- 所属仓库：https://github.com/mulosbron/game-dev-skills
- 清单：`docs/2.5d-pixel-game-tools.md`
