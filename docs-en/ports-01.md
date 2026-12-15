# MiniCPM-V 2.6 INT4 · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Display Text](#node-1) | `DisplayText` | 1 / 0 | `STRING` |
| [MiniCPM VQA](#node-2) | `MiniCPM_VQA` | 11 / 4 | `STRING` |
| [MiniCPM VQA Polished](#node-3) | `MiniCPM_VQA_Polished` | 11 / 2 | `STRING` |
| [Multiple Images Input](#node-4) | `MultipleImagesInput` | 3 / 0 | `IMAGE` |

<a name="node-1"></a>

### Display Text

Workflow ID `DisplayText` · Menu `Comfyui_MiniCPM-V-4_5`

![Display Text · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Output 1 | `STRING` | `STRING` | List |

This node can serve as a workflow output.

<a name="node-2"></a>

### MiniCPM VQA

Workflow ID `MiniCPM_VQA` · Menu `Comfyui_MiniCPM-V-4_5`

![MiniCPM VQA · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Required | `max_new_tokens` | `INT` | Integer |
| Required | `model` | `COMBO` | Dropdown |
| Required | `repetition_penalty` | `FLOAT` | Float |
| Required | `seed` | `INT` | Integer |
| Required | `temperature` | `FLOAT` | 0 to 1 |
| Required | `text` | `STRING` | Text |
| Required | `top_k` | `INT` | Integer |
| Required | `top_p` | `FLOAT` | Float |
| Required | `video_max_num_frames` | `INT` | Integer |
| Required | `video_max_slice_nums` | `INT` | Integer |
| Optional | `source_image_1st` | `IMAGE` | Image batch |
| Optional | `source_image_2nd` | `IMAGE` | Image batch |
| Optional | `source_image_3rd` | `IMAGE` | Image batch |
| Optional | `source_video` | `VIDEO` | Video |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-3"></a>

### MiniCPM VQA Polished

Workflow ID `MiniCPM_VQA_Polished` · Menu `Comfyui_MiniCPM-V-4_5`

![MiniCPM VQA Polished · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Required | `max_new_tokens` | `INT` | Integer |
| Required | `model` | `COMBO` | Dropdown |
| Required | `repetition_penalty` | `FLOAT` | Float |
| Required | `seed` | `INT` | Integer |
| Required | `temperature` | `FLOAT` | 0 to 1 |
| Required | `text` | `STRING` | Text |
| Required | `top_k` | `INT` | Integer |
| Required | `top_p` | `FLOAT` | Float |
| Required | `video_max_num_frames` | `INT` | Integer |
| Required | `video_max_slice_nums` | `INT` | Integer |
| Optional | `source_image` | `IMAGE` | Image batch |
| Optional | `source_video` | `VIDEO` | Video |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-4"></a>

### Multiple Images Input

Workflow ID `MultipleImagesInput` · Menu `Comfyui_MiniCPM-V-4_5`

![Multiple Images Input · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_1` | `IMAGE` | Image batch |
| Required | `image_2` | `IMAGE` | Image batch |
| Required | `inputcount` | `INT` | 2 to 1000 |
| Output 1 | `images` | `IMAGE` | Image batch |

[Node index](nodes.md)
