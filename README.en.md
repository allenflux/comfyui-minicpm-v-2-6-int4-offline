# MiniCPM-V 2.6 INT4

[简体中文](README.md) · English

## About

Ask MiniCPM-V 2.6 INT4 about one or more images. Compare frames, describe scenes, and pass the answer to downstream text nodes.

**Features**

- Ask questions across multiple images or about a video
- Cap the frame and slice counts for video input
- Tune response length, sampling temperature, and repetition penalty

<a name="catalog"></a>

[Browse all 4 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Ask the model to compare two images</summary>

1. Choose two comparison images.
2. Group the images together.
3. Ask what changed between images.
4. Display the model's answer.

Nodes · [Multiple Images Input](docs-en/ports-01.md#node-4) · [MiniCPM VQA](docs-en/ports-01.md#node-2) · [Display Text](docs-en/ports-01.md#node-1)

![Ask the model to compare two images (Chinese diagram)](docs-cn/art/workflow.svg)

![Multiple Images Input wiring diagram](docs-cn/art/node-004.svg)

</details>

<details>
<summary>Group two reference images</summary>

Set `inputcount` to `2` to group a blue image and a gold image.

Example node · [Multiple Images Input](docs-en/ports-01.md#node-4)

![Group two reference images](docs-cn/art/node-004.svg)

</details>

## ComfyUI workflow

[Group two reference images · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/063-minicpm-image-batch.json)

The preview should measure `64 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-minicpm-v-2-6-int4-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `MiniCPM VQA`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
