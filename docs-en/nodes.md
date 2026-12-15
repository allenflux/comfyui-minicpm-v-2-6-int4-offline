# MiniCPM-V 2.6 INT4 · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### Comfyui_MiniCPM-V-4_5

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Display Text](ports-01.md#node-1) | `DisplayText` | 1 / 0 | `STRING` |
| [MiniCPM VQA](ports-01.md#node-2) | `MiniCPM_VQA` | 11 / 4 | `STRING` |
| [MiniCPM VQA Polished](ports-01.md#node-3) | `MiniCPM_VQA_Polished` | 11 / 2 | `STRING` |
| [Multiple Images Input](ports-01.md#node-4) | `MultipleImagesInput` | 3 / 0 | `IMAGE` |
