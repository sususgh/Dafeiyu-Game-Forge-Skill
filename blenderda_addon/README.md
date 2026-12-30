# BlenderDA 原生界面集成

本目录是大肥鱼对 BlenderDA 原生桌面 UI 的第一阶段集成，不是 HTML 仿制界面。面板注册在真实 3D 视图右侧侧栏。

## 当前能力

- 在真实 BlenderDA 3D View Sidebar 注册大肥鱼面板。
- 读取活动对象与编辑模式，进入原生 Sculpt Mode。
- 切换 Draw、Smooth、Grab、Clay、Crease 原生笔刷并控制 X 轴对称。
- 鼠标笔迹由 BlenderDA 视口处理并修改实际网格。
- 本机回环服务通过白名单命令队列与插件交互，不执行任意 Python。

## 尚未实现

DSH 自然语言任务下发、AI 视觉观察、自动鼠标雕刻闭环、实时纠错、完整人物生产链和 Windows 实机验收仍需继续开发。不得将当前结构化命令桥接描述为全自动无人值守建模。

## 命令接口

启动随包 BlenderDA 后，DSH 本地执行器可调用 `POST /api/viewport/commands`，并轮询返回的 `result_url`。支持的命令以 `scripts/session_server.py` 的白名单为准。服务只绑定 `127.0.0.1`。

示例：

```http
POST http://127.0.0.1:8765/api/viewport/commands
Content-Type: application/json

{"command":"CREATE_PRIMITIVE","payload":{"primitive":"UV_SPHERE","name":"AI_Sculpt_Base"}}
```
