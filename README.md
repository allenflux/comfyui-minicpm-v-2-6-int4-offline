<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="MiniCPM-V 2.6 INT4 · 对照多张图片并用文字描述画面差异"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/063-minicpm-image-batch.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

用 MiniCPM-V 2.6 的 INT4 模型对图片提问。可将多张图片一起送入模型，比较画面差异或提取描述，再把回答传给文本节点。

## 使用示例

![准备两张对照图 → 组合为多图输入 → 询问两幅画面的差异 → 显示模型的文字回答](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**4** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-minicpm-v-2-6-int4-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Display Text**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Display Text](docs-cn/ports-01.md#node-1) | `DisplayText` | 1 / 0 | `STRING` |
| [MiniCPM VQA](docs-cn/ports-01.md#node-2) | `MiniCPM_VQA` | 11 / 4 | `STRING` |
| [MiniCPM VQA Polished](docs-cn/ports-01.md#node-3) | `MiniCPM_VQA_Polished` | 11 / 2 | `STRING` |
| [Multiple Images Input](docs-cn/ports-01.md#node-4) | `MultipleImagesInput` | 3 / 0 | `IMAGE` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-minicpm-v-2-6-int4-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_MiniCPM-V-2_6-int4](https://github.com/IuvenisSapiens/ComfyUI_MiniCPM-V-2_6-int4) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `6` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `2` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
