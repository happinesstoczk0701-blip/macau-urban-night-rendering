# Macau Urban Night Rendering

## Purpose
为澳门新葡京周边老城区生成写实夜景建筑表现图，优先保持原始模型/底图中的建筑轮廓、位置、街区布局、道路关系和轴测视角。

## Requirements
- Rhino `.3dm` 模型，或 Rhino 导出的固定视角 PNG/JPG。
- 能实际读取输入并调用图像生成/渲染工具的 Agent 环境。
- `.3dm` 读取能力、图像工具名称、权限和保存路径必须在实际环境验证；本仓库不假定 Coze 自动支持这些能力。

## Skill Location
`.agents/skills/macau-urban-night-rendering/SKILL.md`

## Inputs and Outputs
- Inputs: `inputs/` 中的模型或固定视角图片。
- Outputs: `outputs/macau-night-original.png` 与 `outputs/macau-night-16x9.png`（以真实生成文件为准）。
- 16:9 目标为 1920 × 1080；若工具不能精确输出，记录实际尺寸。

## How to Run
1. 在支持 Agent Skills 的环境中导入/启用本 Skill。
2. 确认环境实际能够访问输入文件。
3. 确认真实可用的图像生成或渲染工具及权限。
4. 显式调用 `macau-urban-night-rendering` 并提供本轮输入。
5. 检查实际生成 PNG，并填写 `tests/test-log.md`。

## Testing
测试模板位于 `tests/test-log.md`。T1、T2、T3 必须基于真实执行记录填写。

## Limitations
Skill 文本本身不会自动获得 Rhino 解析能力或图像生成能力。若环境无法读取 `.3dm`，请从 Rhino 导出固定轴测视角图片。图像生成可能产生空间漂移，必须逐项对照输入检查。Coze 对本 Skill 文件夹结构及调用方式的兼容性，需要在当前桌面客户端实际验证。
