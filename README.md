Skyline Runner

A low-poly floating-island parkour / grappling-hook swinging game built with Unity 6 LTS (6000.0.11f1) + URP + the new Input System.

How to Run (Windows x64)

1. Download SkylineRunner-Windows-x64.zip from this repository's Releases (or use the build artifacts in this directory directly).
2. Extract the archive and double-click SkylineRunner.exe to start the game. No Unity installation is required.

Controls

Key Action
W A S D Move (also works in midair; used for steering while swinging)
Space Jump / rope-kick upward / press once per jump when chaining jumps
Shift (tap) Dash (three charges; the outer ring of the crosshair is the charge indicator)
Shift (hold) Slide; hold Shift + press Space for each jump to chain slide-jumps
Ctrl Deploy / retract glider in midair
Right Mouse Button Grappling hook: fire → reel in → auto-detach after swinging past 90°; press again to cancel manually
Esc / P Pause / resume game

Build Information

· Editor: Unity 6000.0.11f1 (Unity 6 LTS line)
· Rendering Pipeline: Universal Render Pipeline (URP)
· Input: Input System Package (New)
· Target Frame Rate: 120 FPS
· Platform: Windows x64 (DX11 / D3D12 runtimes bundled with the build)

Directory Contents

· SkylineRunner.exe — main game executable
· UnityPlayer.dll / UnityCrashHandler64.exe — Unity runtime and crash reporter
· SkylineRunner_Data/ — game assets, scenes, assemblies, and configuration
· D3D12/, MonoBleedingEdge/ — runtime dependencies
