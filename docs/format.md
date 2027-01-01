# 自有模型仓库格式与制作流程

本仓库用于给 [MCU2-Model-Manager（车辆模型）](https://github.com/DooperJ/MCU2-Model-Manager) 车机应用订阅。
格式与官方示例仓库 [DooperJ/tesla-apviz-models](https://github.com/DooperJ/tesla-apviz-models)（`docs/format.md`）一致。

## 目录结构

```text
README.md
apviz.json                    # 清单，每个模型一项
models/<id>/resources/        # 与原厂包不同的文件，路径与 ap_visualization.zip 内一致（含隐藏的 .import/）
models/<id>/preview/          # spin_00…71.jpg 环绕图（每 5° 一张），shot_*.jpg 状态图，960×600
tools/                        # import_model.py / pack.py / render_preview.*
```

- `<id>`：小写字母和数字，发布后不再改（例如 `myskin`）。车机应用靠它认出是同一个模型。
- 只放 `Ego/` 和 `.import/` 下的文件。不要放完整的 `ap_visualization.zip`、源模型、参考照片或原厂文件。
- 不能删除原厂包里的文件；必须替换至少一个原厂文件（否则模型不会被加载）。
- 同一时间车机只用一个模型，所以各模型在包内可以都用 `Ego/F1/` 这样的路径，不会冲突。
- 版本按 `1.0`、`1.1` 递增。**内容变了就要升版本**，已发布的版本不改内容。
- 车机下载任何一个模型都会取整个仓库，图片和文件不宜过多。

## `apviz.json` 里手写的部分

```json
{
 "id": "myskin", "name": "我的皮肤", "version": "1.0", "author": "你的名字",
 "description": "两句话以内：是什么模型，有哪些动作。",
 "changes": "这一版改了什么，一句话。",
 "requires": {
  "cars": ["MODEL_3"],
  "base_sha256": ["你车上原厂 ap_visualization.zip 的 SHA-256"]
 },
 "root": "models/myskin/resources", "pictures": "models/myskin/preview",
 "shot_titles": {}
}
```

- `base_sha256`：在哪些原厂包上测试过（`sha256sum ap_visualization.zip`）。车机的原厂包不在其中时
  仍可使用，但应用会标"当前系统版本未测试"并在切换前提醒。
- `wheels`：可以不写。写了就只允许这些轮毂配置的车使用；更好的做法是让模型不受轮毂配置影响
  （在 `Ego/3/Model_3.tscn` 根节点上、`wheel_type` 之前写 `wheel_model_path_override = "res://…"`）。
- `shot_titles`：给 `shot_*.jpg` 状态图配标题。内置标题：`shot_lights` 大灯、`shot_brake` 刹车、
  `shot_turn` 转向、`shot_reverse` 倒车、`shot_doors` 车门、`shot_flaps` 前后备箱。
- `files`、`needs`、`preview`、`download_size` 由 `tools/pack.py` 填写，不要手改。

## 制作流程（导入一个成品包）

前提：电脑上有你车机的原厂 `ap_visualization.zip`（环境变量 `BASE`）和车机的 `/usr/bin/godot`（`GODOT`）；
渲染预览图需要 `Xvfb`、Python 3、Pillow（没有就用 `--no-pictures`，预览图后补）。

```sh
# 1. 在 apviz.json 写好该模型的条目
# 2. 导入
BASE=/path/to/原厂包.zip GODOT=/path/to/godot \
  python tools/import_model.py . <id> /path/to/成品包.zip
# 3. 校验
python tools/pack.py --check .
```

导入工具会：核对成品包与原厂包的差异（只允许 `Ego/`、`.import/`，不允许删原厂文件、必须替换至少一个
原厂文件）→ 把差异文件放进 `models/<id>/resources/` → 渲染预览图 → 自动更新清单。
手工改过文件或图片后，运行 `tools/pack.py .` 重新生成清单，再 `tools/pack.py --check .` 校验。

## 兼容性要点

- **引擎**：Godot 3.2.2 运行时的 `ap_visualization.zip`（Intel MCU2，Model 3）。
- **轮毂**：用 `wheel_model_path_override` 让模型始终加载自己的车轮。
- **固件**：节点路径写错或缺少时原厂脚本不报错，只是对应灯不亮。旧固件（如 2025.45）的后雾灯和
  倒车灯各只有一个节点（`fog_rear_lights_global_path`、`reverse_lights_global_path`）。
- 官方仓库已测试的固件原包 SHA-256（可作参考）：
  - `2026.26.200.11`：`de19bdb307f9d75a5684745602d7da0356d2a789592e6d827d0462460f74bcce`
  - `2025.45.32.1`：`a2581d407ed84973323ecd858d4871c890270b5e29cbd456a4a6959a6d94d6f7`

## 推送后在车机端订阅

订阅页添加 `https://github.com/<用户名>/<仓库>`（末尾可加 `@分支`）。
或编辑车机 `/home/thirdparty/apviz-models/data/state/sources.json`：
`{"sources":[{"link":"…"}]}`，然后 `pkill -HUP -x apviz-modelsd` 热加载。
