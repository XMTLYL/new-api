---
name: pixel-perfect
description: >-
  修正 2D 像素游戏的发糊、平移时粗细不均和混用像素尺寸。用于整数倍缩放、
  最近邻过滤、相机吸附和统一像素网格，涵盖 Godot 4、Unity 与网页 Canvas。
  Godot 贴图导入和 HD-2D 布局用 godot-pixel-pipeline。不要用它放大贴图或做超分。
---

# 像素完美渲染

先把项目设置改到整数像素网格上，再动资源和玩法。本摘要不附带上游的检查脚本；仓库里没有 `pixel_perfect.py` 或 `PixelAudit.gd` 时，按下面的规则人工核对，不要编造一条本地命令。

## 何时使用

- 精灵发糊、镜头平移时像素一列胖一列瘦、或者 UI 和世界的像素块大小不一致。
- 工程刚搭相机、视口或导入预设的时候。
- 适用 Godot 4.2+（才有 `scale_mode = integer`）、Unity 2D / URP，以及网页 Canvas、Phaser 或自写渲染。

动手前先看现有窗口、视口、拉伸、过滤、mipmap、压缩、相机缩放和 UI 缩放。已有资源的基础分辨率能留就留。若精灵的像素块大小不一致，或 AI 出图没有对齐网格，先列出文件问用户，不要擅自缩放。

## 关键约定

画面坏掉通常只有三类：线性过滤、mipmap 或有损压缩把相邻像素拌在一起；小数倍缩放（例如 5.45 倍）让相邻列变成 5 像素和 6 像素；某个精灵或 UI 用了 2 倍，叠在 1 倍世界上。

对应规则：

1. 所有精灵过滤用最近邻。Unity 里是 Point。关闭 mipmap，压缩用无损或 None。
2. 只定一个基础分辨率，缩放倍数取 `max(1, min(floor(窗口宽 / 基础宽), floor(窗口高 / 基础高)))`。余数用黑边，不要拉满。
3. 绘制时把相机和精灵位置吸附到整数游戏像素。
4. 全场景只有一种像素尺寸。节点连同父节点的缩放绝对值应为 1；水平或垂直翻转用 -1 可以。
5. 运行时不要做任意角度旋转，只允许 0°、90°、180°、270°，其他角度用预先画好的帧。
6. 像素字体按原始字号画，关掉抗锯齿。
7. 粒子和特效落在同一像素网格上。
8. 新图进项目前，用横向、纵向同色游程的最大公约数估计真实像素块大小，对照 1 倍瓦片。

上游给出的两组参考基础分辨率：320×180 在 1080p、1440p、4K 上分别是 6、8、12 倍且没有黑边；384×216 在 1080p 是 5 倍、4K 是 10 倍且没有黑边，1440p 是 6 倍并带 (128, 72) 黑边，1366×768 是 3 倍并带 (107, 60) 黑边。

Godot 4.2+ 若走这条技能的视口方案：基础分辨率写进 viewport，窗口覆盖用桌面分辨率，`stretch/mode` 用 `viewport`，`scale_mode` 用 `integer`，画布默认过滤为 0，并打开 `snap_2d_transforms_to_pixel` 与 `snap_2d_vertices_to_pixel`。字体导入关闭抗锯齿。`godot-pixel-pipeline` 对普通 2D 写的是 `canvas_items` 拉伸；两种都是整数缩放，但一个项目只选一种。

Unity：精灵 Point、Compression None、关闭 Mip Maps，全项目同一个 Pixels Per Unit。加上与该分辨率和 PPU 一致的 Pixel Perfect Camera，并关掉抗锯齿。

网页或自写引擎：先把游戏和 HUD 画到基础分辨率的离屏目标，再用最近邻整图贴到带黑边的整数位置。Canvas 关闭 `imageSmoothingEnabled`，CSS 使用 `image-rendering: pixelated`。

## 注意事项

- 父节点缩放过，子节点自己的 `scale` 仍可能是 1。要看全局缩放。
- 项目默认最近邻盖不住某个精灵或材质上手动设的线性过滤。
- 扩散模型的“像素图”常返回像素块大小 1，因为碎点没有对齐网格。标出来给用户看，不要直接最近邻缩小。
- HUD 必须画在基础分辨率视口里，不要在低分辨率世界上再叠一层 2 倍界面。
- 只改项目默认值不够。小数 `Camera2D.zoom`、30° 旋转和默认抗锯齿标签都要单独查。

## 来源

原创摘要，不是上游正文的副本。

- 上游 SKILL.md：https://github.com/mulosbron/game-dev-skills/blob/main/skills/pixel-perfect/SKILL.md
- 所属仓库：https://github.com/mulosbron/game-dev-skills
- 清单：`docs/2.5d-pixel-game-tools.md`
