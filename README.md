# Skyline Runner

低多边形浮空岛跑酷 / 钩索摆荡游戏，基于 **Unity 6 LTS（6000.0.11f1）+ URP + 新 Input System** 构建。

## 运行方式（Windows x64）

1. 从本仓库 Release 下载 `SkylineRunner-Windows-x64.zip`（或直接使用本目录中的构建产物）。
2. 解压后双击 **`SkylineRunner.exe`** 即可开始游戏，无需安装 Unity。

## 操作按键

| 按键 | 动作 |
| --- | --- |
| `W A S D` | 移动（空中也可推动，摆荡时用于转向） |
| `空格` | 跳跃 / 蹬索上升 / 连跳时每跳按一次 |
| `Shift` 点按 | 冲刺（三段充能，准心外圈为充能环） |
| `Shift` 长按 | 滑铲；按住 Shift + 每跳按空格 = 滑铲跳连跳 |
| `Ctrl` | 空中展开 / 收起滑翔翼 |
| `右键` | 钩索：射出 → 卷收 → 摆过 90° 自动脱钩；再按一次主动取消 |
| `Esc` / `P` | 暂停 / 返回游戏 |

## 构建信息

- 编辑器：Unity 6000.0.11f1（Unity 6 LTS 线）
- 渲染管线：Universal Render Pipeline (URP)
- 输入：Input System Package (New)
- 目标帧率：120 FPS
- 平台：Windows x64（DX11 / D3D12 运行时随包附带）

## 目录说明

- `SkylineRunner.exe` — 游戏主程序
- `UnityPlayer.dll` / `UnityCrashHandler64.exe` — Unity 运行时与崩溃上报
- `SkylineRunner_Data/` — 游戏资源、场景、程序集与配置
- `D3D12/`、`MonoBleedingEdge/` — 运行时依赖
