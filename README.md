# 大肥鱼 Game Forge Skill

独立的大肥鱼 AI 游戏资产制作 Skill。**唯一 3D 生产引擎为 BlenderDA**；本仓库维护 Skill 工作流、建模插件、任务服务、打包器和测试。BlenderDA 引擎源码仍由上游仓库维护，不在这里复制成第二份。

## 目标

通过自然语言驱动游戏资产制作：角色/NPC/怪物、武器装备、道具、建筑与场景；支持 3D 建模、精细化雕刻、UV、PBR 贴图、骨骼、动画、LOD/碰撞准备和游戏格式导出。

目标是可编辑且经过检查的游戏资产，而非只输出效果图。当前能力与未完成项以 `SKILL.md`、`WORKSTATION_SPEC.md` 和 CI 结果为准。

## 仓库边界

- 本仓库：独立 Skill、AI 工作流、BlenderDA 插件、会话桥接、游戏资产 Pipeline、测试和发行包组装。
- 上游引擎：[`sususgh/blenderDA`](https://github.com/sususgh/blenderDA)，唯一允许的 3D 引擎来源。
- DSH：通过授权的本地执行能力调用本 Skill；不在 Skill 内另建平行 AI API。

## 当前目录

- `SKILL.md`：Skill 行为、工具调用和质量门槛。
- `scripts/`：BlenderDA Worker、人物 Pipeline、桌面输入、会话服务、启动器和打包器。
- `blenderda_addon/`：BlenderDA 原生工作站面板及命令接收插件。
- `workstation/`：本地工作站 UI。
- `schemas/`：结构化任务 Schema。
- `tests/`：协议、目录布局、打包和插件合同测试。
- `WORKSTATION_SPEC.md`：产品体验和验收规格。

## 在 DSH 电脑客户端中安装

本仓库根目录就是 Skill 根目录，包含顶层 `SKILL.md`，可作为 Agent Skill 导入；不需要先安装成 DSH 插件/npm 包。

### 方式 A：从 DSH 的 Skills 页面导入（优先）

1. 打开 DSH Desktop 的 Skills / Skill Manager / Import from GitHub（不同版本菜单名称可能不同）。
2. 粘贴：`https://github.com/sususgh/Dafeiyu-Game-Forge-Skill`
3. 选择仓库根目录的 Skill 并确认导入。
4. 在已安装列表中确认 `dafeiyu-blenderda-3d-creator`，刷新 Skill 列表或新开会话。

### 方式 B：让 DSH 助手协助导入

将下面指令发给 DSH 助手。助手必须先检查真实 Skill 目录与权限，不覆盖同名目录，也不执行未经审阅的脚本。

```text
请安装 GitHub 仓库 https://github.com/sususgh/Dafeiyu-Game-Forge-Skill 作为我的用户级 DSH Skill。
先检查当前 DSH 版本、实际 Skill 搜索目录和写入权限；确认仓库根目录 SKILL.md 的 YAML frontmatter 有效后，将仓库内容安装到用户 Skill 目录下的 dafeiyu-blenderda-3d-creator 文件夹。不要覆盖同名目录；若已存在，先报告并询问是否更新。安装后重新扫描 Skill，并报告实际路径、识别到的 Skill 名称和缺失依赖。
注意：安装 Skill 文件不代表 BlenderDA 引擎已安装。检查 runtime 是否存在；若缺失，明确报告，不要假称已经可以建模，也不要执行建模测试。
```

> 不同 DSH 发行版的菜单和目录可能不同。若客户端没有 GitHub 导入功能，方式 B 需要客户端提供本地文件读写能力；仅在聊天里发送仓库名称不能绕过权限。

### 当前安装边界

- 可导入：Skill 指令、Worker/服务源码、BlenderDA 插件源码、Schema、启动器和工作站前端。
- 当前源码仓库不包含 Windows x64 完整 BlenderDA 二进制运行时。
- 因此可以先安装并让 DSH 识别 Skill，但在引擎构建和部署完成前，不能承诺安装后立即开始真实 3D 建模。

## 开发测试

需要 Python 3.11+；这些合同测试不要求安装 BlenderDA：

```bash
python -m compileall -q scripts blenderda_addon tests
python -m json.tool schemas/scene-request.schema.json
python -m unittest discover -s tests -v
```

GitHub Actions 会在 push、PR 和手动触发时运行同一组检查：[`.github/workflows/skill-ci.yml`](.github/workflows/skill-ci.yml)。

## 构建包含引擎的发行包

源码仓库不存放大型引擎二进制。先从 BlenderDA 仓库的指定提交构建出完整引擎目录，再将该目录传给打包器：

```bash
python scripts/build_bundle.py \
  --engine-dir /path/to/BlenderDA-build \
  --platform windows-x64 \
  --source-revision <exact-blenderda-commit-sha> \
  --output dist/Dafeiyu-Game-Forge-Skill-windows-x64.zip
```

Windows 完整包通过随包 PowerShell 启动器启动：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\\scripts\\engine_launcher.ps1 -Interactive
```

启动器只使用 ZIP 内的 `runtime/<platform>/`，不会静默调用用户电脑上另装的建模软件。**只有构建、解压后二次启动和实际运行验收全部通过，才能称为自包含可安装包。** 目前仓库 CI 是源码合同测试，不等于 Windows 实机或 GPU 验收。

## 游戏资产质量门槛

- Draft：比例和轮廓灰模。
- Game-ready：拓扑、UV、材质、必要的骨骼/碰撞/LOD 与目标引擎导入检查。
- Hero/High detail：高精度雕刻、微表面贴图、变形测试和渲染验收。

Unreal、Unity、Godot 是导出目标，不是替代建模引擎。导出后必须在目标项目中验证比例、轴向、材质、骨骼和动画。

## 许可与再分发

BlenderDA 及随包第三方组件的许可和通知必须按实际固定的源码提交逐项核实。许可证与第三方声明未核验完成前，不发布包含引擎二进制的公开发行包。
