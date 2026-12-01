---
name: godot-shaders
description: >-
  编写或移植 Godot 4.x 的 .gdshader，接 ShaderMaterial，或排查 SHADER ERROR、
  颜色发灰和绘制顺序错误。覆盖 canvas_item、spatial、粒子与屏幕后处理的语法和内置变量。
  描边、消融等效果的数学本身不在本技能；像素贴图采样默认最近邻。瓦片节点用 godot-tilemap。
---

# Godot 4 着色器

本摘要讲 Godot 着色语言怎么写、怎么接到材质上。上游核对时间是 2026-11-30，对照 Godot 4.7.2-stable。跨引擎的效果公式、以及本仓库没有收录的 `shader-programming` 技能，不要假装本地已经有那份全文。

## 何时使用

- 新建或修改 `.gdshader`，把着色器挂到精灵、网格或全屏画面上。
- 编译报 `SHADER ERROR`，从 GDScript 改 uniform，或效果发灰、排序错、不投射阴影。
- 像素描边、调色板、消融和 HD-2D 后处理，只要落在 Godot 语法上。

不负责：只调 `StandardMaterial3D`、灯光和环境；也不负责 GPUParticles 节点面板上的非着色器属性。效果算法先想清楚，再回到这里选 Godot 的输出变量。

## 关键约定

第一行写着色器类型。`canvas_item` 用于 Sprite2D、TextureRect、Control；`spatial` 用于 3D 网格。另外还有 `particles`、`sky`、`fog`，以及 4.7 起给 `DrawableTexture2D` 用的 `texture_blit`。

`canvas_item` 的片段输出写 `COLOR`。`spatial` 的片段里写 `ALBEDO`、`EMISSION`、`ROUGHNESS`、`METALLIC`；这个阶段的 `COLOR` 是只读顶点色，赋值会编译失败。`vertex()` 改几何，`light()` 替换光照。

可调参数做成 `uniform`，并加提示：颜色用 `source_color`，滑杆用 `hint_range`。没有 `source_color` 的颜色会被当成线性原始值，看起来发灰或发暗。场景里用 `ShaderMaterial` 的 `shader_parameter/...`，代码里用 `set_shader_parameter`。

采样节点自己的贴图时，`TEXTURE` 就是那张图。UV 超出 0 到 1 默认夹紧；要平铺就给采样器加 `repeat_enable`，或打开节点的 `texture_repeat`。

屏幕后处理在 4.x 不要再用 3.x 的 `SCREEN_TEXTURE` / `DEPTH_TEXTURE`。声明 `uniform sampler2D screen_tex : hint_screen_texture`，用 `SCREEN_UV` 采样。深度用 `hint_depth_texture`。Forward+ 还可以用 `hint_normal_roughness_texture`。3.x 的 `hint_color` / `hint_albedo` 改成 `source_color`；`hint_white` / `hint_black` 改成 `hint_default_white` / `hint_default_black`。`canvas_item` 顶点阶段用 `MODEL_MATRIX`、`CANVAS_MATRIX`、`SCREEN_MATRIX`，不要沿用 `MODELVIEW_MATRIX`。

像素图、调色板和描边采样用 `filter_nearest`。柔和模糊可以单独对屏幕纹理用线性，但不要让线性采样去读角色贴图。Godot Palette Swap 一类换色也要最近邻，见清单里的说明。

`spatial` 里只要读或写 `ALPHA`，材质就会进透明管线，哪怕结果永远是 1，从而排序错、不投射阴影或跳过 SSAO。硬边镂空用 `ALPHA_SCISSOR_THRESHOLD`，留在不透明通道。`discard` 会打断提前深度测试，能用镂空就少用。

`TIME` 默认约 3600 秒回绕一次，周期要能整除这个上限，或自己传入时间 uniform，否则效果会每小时跳一下。

## 注意事项

- `load()` 不会立刻编译着色器。要触发编译，可在无头脚本里对每个 `.gdshader` 调用 `get_shader_uniform_list()`。无头虚拟渲染器能抓住语法、未知内置变量和错误输出，但看不到真实 GPU 画面，仍要在项目的 Forward+、Mobile 或 Compatibility 里看一眼。
- 嵌在 `.tscn` 里的着色器子资源不是独立文件，无头扫文件会漏掉。
- 机器上没有 `godot`、`godot4` 或 `GODOT_BIN` 时，请用户跑检查并把日志贴回来，不要假装已经编译通过。
- 场景里的材质路径写错时，只看着色器日志不够，还要核对 `ext_resource`。

## 来源

原创摘要，不是上游正文的副本。上游附带的参考长文和检查脚本没有放进本仓库。

- 上游 SKILL.md：https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/godot/godot-shaders/SKILL.md
- 所属仓库：https://github.com/gamedev-skills/awesome-gamedev-agent-skills
- Godot 着色语言：https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/shading_language.html
- 清单：`docs/2.5d-pixel-game-tools.md`
