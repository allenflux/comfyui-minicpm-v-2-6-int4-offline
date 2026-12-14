# ComfyUI\_MiniCPM-V-2\_6-int4 · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Display Text](#node-1) | `DisplayText` | 1 / 0 | `STRING` |
| [MiniCPM VQA](#node-2) | `MiniCPM_VQA` | 11 / 4 | `STRING` |
| [MiniCPM VQA Polished](#node-3) | `MiniCPM_VQA_Polished` | 11 / 2 | `STRING` |
| [Multiple Images Input](#node-4) | `MultipleImagesInput` | 3 / 0 | `IMAGE` |

<a name="node-1"></a>

### Display Text

工作流标识 `DisplayText`　·　菜单 `Comfyui_MiniCPM-V-4_5`

```mermaid
flowchart LR
    N["Display Text"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 列表 |

可作为工作流执行终点。

<a name="node-2"></a>

### MiniCPM VQA

工作流标识 `MiniCPM_VQA`　·　菜单 `Comfyui_MiniCPM-V-4_5`

```mermaid
flowchart LR
    N["MiniCPM VQA"]
    A["keep_model_loaded · BOOLEAN<br/>max_new_tokens · INT<br/>model · COMBO<br/>repetition_penalty · FLOAT<br/>另有 7 项"] -->|必填| N
    B["source_image_1st · IMAGE<br/>source_image_2nd · IMAGE<br/>source_image_3rd · IMAGE<br/>source_video · VIDEO"] -->|可选| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 必填 | `max_new_tokens` | `INT` | 整数 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `repetition_penalty` | `FLOAT` | 浮点数 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `temperature` | `FLOAT` | 0 ～ 1 |
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `top_k` | `INT` | 整数 |
| 必填 | `top_p` | `FLOAT` | 浮点数 |
| 必填 | `video_max_num_frames` | `INT` | 整数 |
| 必填 | `video_max_slice_nums` | `INT` | 整数 |
| 可选 | `source_image_1st` | `IMAGE` | 图像批次 |
| 可选 | `source_image_2nd` | `IMAGE` | 图像批次 |
| 可选 | `source_image_3rd` | `IMAGE` | 图像批次 |
| 可选 | `source_video` | `VIDEO` | 视频 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-3"></a>

### MiniCPM VQA Polished

工作流标识 `MiniCPM_VQA_Polished`　·　菜单 `Comfyui_MiniCPM-V-4_5`

```mermaid
flowchart LR
    N["MiniCPM VQA Polished"]
    A["keep_model_loaded · BOOLEAN<br/>max_new_tokens · INT<br/>model · COMBO<br/>repetition_penalty · FLOAT<br/>另有 7 项"] -->|必填| N
    B["source_image · IMAGE<br/>source_video · VIDEO"] -->|可选| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 必填 | `max_new_tokens` | `INT` | 整数 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `repetition_penalty` | `FLOAT` | 浮点数 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `temperature` | `FLOAT` | 0 ～ 1 |
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `top_k` | `INT` | 整数 |
| 必填 | `top_p` | `FLOAT` | 浮点数 |
| 必填 | `video_max_num_frames` | `INT` | 整数 |
| 必填 | `video_max_slice_nums` | `INT` | 整数 |
| 可选 | `source_image` | `IMAGE` | 图像批次 |
| 可选 | `source_video` | `VIDEO` | 视频 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-4"></a>

### Multiple Images Input

工作流标识 `MultipleImagesInput`　·　菜单 `Comfyui_MiniCPM-V-4_5`

```mermaid
flowchart LR
    N["Multiple Images Input"]
    A["image_1 · IMAGE<br/>image_2 · IMAGE<br/>inputcount · INT"] -->|必填| N
    N -->|输出| Z["images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_1` | `IMAGE` | 图像批次 |
| 必填 | `image_2` | `IMAGE` | 图像批次 |
| 必填 | `inputcount` | `INT` | 2 ～ 1000 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)
