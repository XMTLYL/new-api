---
name: godot-tilemap
description: >-
  用 Godot 4.x 的 TileMapLayer 和 TileSet 写瓦片关卡，包括图集、碰撞、自定义数据、
  地形自动拼接和运行时 set_cell。从已弃用的 TileMap 迁移，或把 Tiled / LDtk 导入结果接到代码时使用。
  不用于 Unity 瓦片、绘制瓦片图，或角色移动手感。等轴地图也用 TileMapLayer，不要退回旧节点。
---

# Godot TileMapLayer

上游核对时间是 2026-11-30，对照 Godot 4.7.2-stable。`TileMap` 从 4.3 起弃用，一层一个 `TileMapLayer`。本仓库没有上游的工程检查脚本；下面的约定可以直接写在项目里。

## 何时使用

- 做 2D 或等轴瓦片关卡，配置碰撞、导航、遮挡和自定义数据，或在运行时读写格子。
- 把旧的单节点多层 `TileMap` 拆开。旧 API 带前导图层参数的 `set_cell(layer, ...)` 不能用在 `TileMapLayer` 上。
- Tiled / LDtk 导入之后，仍要用 Godot 的格子坐标放置或查询。

不负责：角色怎么在格子上走、一般刚体和射线、程序生成算法本身、以及画瓦片图。画图和规格用 `create-game-assets`。等轴只是 TileSet 的格子形状加 Y 排序，节点类型仍然是 `TileMapLayer`。

## 关键约定

每一层（背景、墙、前景）一个 `TileMapLayer`，挂在同一个 `Node2D` 下，共用一份存成外部 `.tres` 的 `TileSet`。场景里的 `tile_map_data` 是字节数组，不要手改；放置用编辑器，或用生成脚本调用 API。

在 TileSet 上添加物理层、导航层、遮挡和带类型的自定义数据（例如整数 `damage`、布尔 `is_ladder`）。图集源先设好纹理和 `texture_region_size`，先 `add_source` 再 `create_tile`，否则格子还不知道这些数据层，也会报“格子在纹理外面”。碰撞多边形的点相对格子中心，不是相对角。

运行时：

```gdscript
layer.set_cell(cell, source_id, atlas_coords)
layer.erase_cell(cell)
layer.set_cells_terrain_connect(cells, terrain_set, terrain, true)
```

`get_cell_tile_data` 在空格子和非图集源上返回空，先判断再读自定义数据。读一个没定义的数据层名字会报错。

鼠标点到的格子：事件的 `position` 是视口像素，镜头滚动或缩放后不能直接用。先 `make_input_local`，或用 `get_local_mouse_position()`，再 `local_to_map`。世界坐标要先 `to_local`。

`collision_enabled` 和 `navigation_enabled` 默认开着。装饰层关掉，否则会多出碰撞和导航。碰撞没生效时，同时看图层开关、格子上有没有对应物理层的多边形，以及物理层位与刚体遮罩是否一致。

地形拼接要求 TileSet 里各种邻接组合都定义过，缺了会铺出占位块。运行时改动会攒到帧末；只有立刻要读内部结果时才调用 `update_internals()`，不要放在循环里。

无头测试前先让 Godot 导入贴图。断言应包括：放下去的墙能取到 `TileData`，并且物理层 0 上有碰撞多边形。没有 Godot 可执行文件时，把命令交给用户跑。

## 注意事项

- 自定义数据是有名字、有类型的，先在 TileSet 上声明。
- 碰撞多边形没加之前，测试会把“有格子”误当成“能挡住人”。
- 等轴和六角改变的是格子形状与邻接，不是换回 `TileMap`。Y 排序用来处理前后遮挡。
- 瓦片出血用资源阶段的外扩处理，不要在着色器里靠线性过滤糊过去。见清单中的 Tile Extruder。

## 来源

原创摘要，不是上游正文的副本。

- 上游 SKILL.md：https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/godot/godot-tilemap/SKILL.md
- 所属仓库：https://github.com/gamedev-skills/awesome-gamedev-agent-skills
- 官方说明：https://docs.godotengine.org/en/stable/tutorials/2d/using_tilemaps.html
- 清单：`docs/2.5d-pixel-game-tools.md`
