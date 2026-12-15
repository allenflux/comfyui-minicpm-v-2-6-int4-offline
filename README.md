# MiniCPM-V 2.6 INT4

简体中文 · [English](README.en.md)

## 简介

用 MiniCPM-V 2.6 的 INT4 模型对图片提问。

**主要功能**

- 支持多图对照提问和视频问答
- 视频输入可限制抽帧数与切片数
- 可设置回答长度、采样温度及重复惩罚

<a name="catalog"></a>

[查看全部 4 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>让模型比较两张图片</summary>

把两张对照图放进同一次提问，指定需要比较的区域，例如背景中的物体或人物的姿势。模型的文字回答可以直接显示，也能传给后续文本节点。

相关节点　[Multiple Images Input](docs-cn/ports-01.md#node-4) · [MiniCPM VQA](docs-cn/ports-01.md#node-2) · [Display Text](docs-cn/ports-01.md#node-1)

![让模型比较两张图片](docs-cn/art/workflow.svg)

![Multiple Images Input 接线图](docs-cn/art/node-004.svg)

</details>

<details>
<summary>组合两张参考图</summary>

将 `inputcount` 设为 `2`，把蓝色和金色两张纯色图合并为多图输入。

示例节点　[Multiple Images Input](docs-cn/ports-01.md#node-4)

![组合两张参考图](docs-cn/art/node-004.svg)

</details>

## ComfyUI 工作流

[组合两张参考图 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/063-minicpm-image-batch.json)

预览图尺寸应为 `64 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-minicpm-v-2-6-int4-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `MiniCPM VQA`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
