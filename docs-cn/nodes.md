# MiniCPM-V 2.6 INT4 · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### Comfyui_MiniCPM-V-4_5

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Display Text](ports-01.md#node-1) | `DisplayText` | 1 / 0 | `STRING` |
| [MiniCPM VQA](ports-01.md#node-2) | `MiniCPM_VQA` | 11 / 4 | `STRING` |
| [MiniCPM VQA Polished](ports-01.md#node-3) | `MiniCPM_VQA_Polished` | 11 / 2 | `STRING` |
| [Multiple Images Input](ports-01.md#node-4) | `MultipleImagesInput` | 3 / 0 | `IMAGE` |
