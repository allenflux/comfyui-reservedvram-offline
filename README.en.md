# ReservedVRAM

[简体中文](README.md) · English

## About

Set ComfyUI's VRAM reserve at a specific workflow stage. Pass data through and inspect the applied reserve in gigabytes.

**Features**

- Choose a fixed or automatic VRAM reserve
- Cap the automatic reserve with `auto_max_reserved`
- Pass data through and read the applied reserve in GB

<details>
<summary>Supported options for common parameters</summary>

- [Set Reserved VRAM(GB) ⚙️](#node-1) · `mode`  
  `manual` · `auto`

</details>

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Reserve VRAM for the next stage</summary>

1. Connect the upstream data.
2. Choose a VRAM reserve mode.
3. Set the amount or automatic limit.
4. Check the reserve and forward the data.

Nodes · [Set Reserved VRAM(GB) ⚙️](#node-1)

![Reserve VRAM for the next stage (Chinese diagram)](docs-cn/art/workflow.svg)

![Set Reserved VRAM(GB) ⚙️ wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Reserve VRAM automatically</summary>

The `auto` mode passes text through `anything` with `clean_gpu_before` disabled.

Example node · [Set Reserved VRAM(GB) ⚙️](#node-1)

![Reserve VRAM automatically](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Set a VRAM reserve and monitor GPU usage</summary>

![Set a VRAM reserve and monitor GPU usage](image/example.jpg)

</details>

## ComfyUI workflow

Run this example on an idle instance. It changes memory or model state.

[Reserve VRAM automatically · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/180-reserved-vram-setter.json)

The preview should contain `vram-ok`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-reservedvram-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Set Reserved VRAM(GB) ⚙️`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Set Reserved VRAM(GB) ⚙️</summary>

Workflow ID `ReservedVRAMSetter` · Menu `VRAM`

![Set Reserved VRAM(GB) ⚙️ · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `reserved` | `FLOAT` | Float |
| Required | `mode` | `COMBO` | `manual` / `auto` |
| Required | `seed` | `INT` | Integer |
| Required | `auto_max_reserved` | `FLOAT` | Float |
| Required | `clean_gpu_before` | `BOOLEAN` | Boolean |
| Optional | `anything` | `*` | Wildcard |
| Output 1 | `output` | `*` | Wildcard |
| Output 2 | `SEED` | `INT` | Integer |
| Output 3 | `Reserved(GB)` | `FLOAT` | Float |

This node can serve as a workflow output.

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
