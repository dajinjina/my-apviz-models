# 我的 Tesla MCU2 自车模型源（apviz models）

供车机应用 [MCU2-Model-Manager（车辆模型）](https://github.com/DooperJ/MCU2-Model-Manager) 订阅的自定义模型仓库。

## 当前模型

| 编号 | 模型 | 版本 | 说明 |
|------|------|------|------|
| `labubu` | Labubu 涂装 | 1.0 | Labubu 涂鸦改色膜贴到原厂 Model 3 车身，原厂换肤管线自动应用 |


## 在车机上订阅本仓库

1. 在车机应用菜单打开 **车辆模型**，进入 **订阅** 页。
2. 添加仓库链接（任选一种写法）：
   - `https://github.com/<你的用户名>/<仓库名>`
   - 指定分支或标签：`https://github.com/<你的用户名>/<仓库名>@main`
   - GitLab 同理：`https://gitlab.com/<组>/<仓库>`；自建 GitLab：`gitlab+https://<地址>/<组>/<仓库>`
3. 也可以直接编辑车机上的
   `/home/thirdparty/apviz-models/data/state/sources.json`（内容形如 `{"sources":[{"link":"…"}]}`），
   然后执行 `pkill -HUP -x apviz-modelsd` 热加载。

## 仓库结构

```text
apviz.json                       # 模型清单（手写基本信息，其余由 tools/pack.py 自动生成）
models/<id>/resources/           # 与原厂包不同的文件，路径与 ap_visualization.zip 内一致（含隐藏的 .import/）
models/<id>/preview/             # spin_00…71.jpg 环绕图（每 5° 一张）+ shot_*.jpg 状态图，960×600
tools/                           # 导入成品包、渲染预览图、核对清单（来自 DooperJ/tesla-apviz-models，GPL-3.0）
docs/format.md                   # 详细格式说明与制作流程
```

## 添加一个新模型（三步）

前提：电脑上需要你车机的原厂 `ap_visualization.zip`（`BASE`）、车机的 `/usr/bin/godot`（`GODOT`）；
渲染预览图还需要 `Xvfb`、Python 3 和 Pillow。

1. 在 `apviz.json` 里按现有条目复制一份，填好 `id`、`name`、`version`、`author`、`description`、
   `changes`、`requires`（把 `base_sha256` 换成你车上原厂包的 SHA-256：`sha256sum ap_visualization.zip`），
   并把 `root` / `pictures` 指向 `models/<新id>/...`。
2. 运行导入工具（在 Git Bash / WSL / Linux 下）：

   ```sh
   BASE=/path/to/原厂包.zip GODOT=/path/to/godot \
     python tools/import_model.py . <id> /path/to/成品包.zip
   ```

   它会自动取出成品包与原厂包的差异文件、渲染预览图并更新清单。
   `--no-pictures` 可跳过渲染预览（之后自己放 `spin_*.jpg` / `shot_*.jpg` 也行，960×600）。
3. 校验并推送：

   ```sh
   python tools/pack.py --check .
   git add -A && git commit -m "add model <id>" && git push
   ```

   推送后，车机端在订阅页刷新即可看到新模型。

## 硬性规则（工具会强制检查）

- `<id>`：小写字母和数字，发布后不再改（车机靠它认模型）。
- 只允许 `Ego/` 和 `.import/` 下的文件；不能删除原厂包里的文件；必须替换至少一个原厂文件
  （如 `Ego/3/Model_3.tscn`），否则模型不会被加载。
- 不要放完整的 `ap_visualization.zip`、源模型、参考照片或任何 Tesla 原厂资产。
- 版本按 `1.0`、`1.1` 递增；**内容变了必须升版本**，已发布的版本不改内容。
- 下载任一模型都会拉取整个仓库，图片和文件不宜过多。

## 安全提示

- 模型包只替换 `Ego/` 和 `.import/` 下的文件，但 Godot 场景可携带脚本——请只让信任的人使用你的源。
- 车机端切换模型请在 **P 挡** 进行；原厂文件不做任何改写，重启车机即恢复原厂。

## 许可

工具脚本取自 [DooperJ/tesla-apviz-models](https://github.com/DooperJ/tesla-apviz-models)（GPL-3.0），
本仓库同样以 GPL-3.0 发布。请勿在仓库中存放任何 Tesla 原厂资产。
