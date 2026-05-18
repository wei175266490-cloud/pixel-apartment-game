# AGENTS.md

PixelApartmentGame 项目中 AI Agent 的工作指南。

## 项目概况

PixelApartmentGame 是一款使用 Unity 开发的像素风公寓管理模拟游戏。

## Agent 工作流

1. 阅读 `project/` 目录下的文档，了解游戏愿景、GDD 和美术方向。
2. 在实现任何功能之前，先查阅 `specs/` 中的系统规格文档。
3. 任务以 YAML 文件定义在 `tasks/` 中，并在 `task_manifest.yaml` 中跟踪状态。
4. 每个 Agent 角色定义在 `agents/` 目录下 —— 根据任务选择合适的角色。

## 通用规则

- 遵循 specs 中定义的架构。如果某个系统尚无规格文档，先编写规格再实现。
- 开始和完成任务时更新 `task_manifest.yaml` 中的任务状态。
- 设计决策变更时同步更新 GDD 和 specs。
- 所有代码遵循 Unity C# 规范。

## Unity 编辑器配置交付要求

Claude Code 能修改文件和脚本，但 Unity 的很多功能需要在编辑器内完成配置（创建 GameObject、挂载组件、绑定 Inspector 引用、创建 Prefab、配置 Canvas、配置 EventSystem、创建 ScriptableObject 等）。每次开发任务必须弥补这个差距。

### Unity Dev Agent 要求

1. **Editor Setup Guide** —— 每次开发任务必须输出配置指南到 `specs/unity-setup/<任务名>.md`，包含：Scene Hierarchy、Component Attachment、Inspector Binding、Prefab Setup、Play Mode Verification、Known Limitations。
2. **Editor Automation Script** —— 如果任务涉及 3 个以上 GameObject、Prefab、Inspector 引用或场景配置项，**必须**提供 Editor 自动化脚本，存放于 `UnityClient/Assets/Editor/PixelApartmentSetup/<任务名>Setup.cs`。
3. **禁止只交付脚本** —— 没有编辑器配置说明的 `.cs` 文件视为未完成交付。每份脚本必须配有对应的 Setup Guide。
4. **优先自动化** —— 使用 Runtime Bootstrap 或 Editor Script 自动解析引用，尽量避免人工在 Inspector 中拖拽赋值。

### QA Agent 要求

1. **审查配置完整性** —— 验证 Setup Guide 六个章节是否齐全且准确。
2. **自动化检查** —— 每次开发任务后扫描：Missing Script、NullReferenceException、MissingReferenceException、Prefab 引用丢失、Button OnClick 未绑定、Canvas/EventSystem 缺失。
3. **QA 报告** —— 审查结果保存到 `specs/unity-setup/<任务名>-qa-report.md`。

完整定义详见 `agents/unity-dev.md` 和 `agents/qa.md`。
