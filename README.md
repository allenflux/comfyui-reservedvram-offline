# ReservedVRAM

简体中文 · [English](README.en.md)

## 简介

在执行流程中设置 ComfyUI 的显存预留量，给后续处理留出空间。

**主要功能**

- 支持固定预留量和自动预留模式
- 用 `auto_max_reserved` 设置自动模式上限
- 透传输入数据，并以 GB 返回实际预留量

<details>
<summary>常用参数的可选值</summary>

- [Set Reserved VRAM(GB) ⚙️](#node-1) · `mode`  
  `manual` · `auto`

</details>

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>为下游步骤预留显存</summary>

在显存需求较高的步骤前接入预留节点，选择固定值或设置自动模式的上限。通过输出核对实际预留量，再将原数据传给下一步。

相关节点　[Set Reserved VRAM(GB) ⚙️](#node-1)

![为下游步骤预留显存](docs-cn/art/workflow.svg)

![Set Reserved VRAM(GB) ⚙️ 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>自动预留显存</summary>

使用 `auto` 模式并关闭 `clean_gpu_before`，通过 `anything` 传递测试文本。

示例节点　[Set Reserved VRAM(GB) ⚙️](#node-1)

![自动预留显存](docs-cn/art/node-001.svg)

</details>

<details>
<summary>设置显存预留并观察 GPU 占用</summary>

![设置显存预留并观察 GPU 占用](image/example.jpg)

</details>

## ComfyUI 工作流

此示例会改变显存或模型加载状态，建议在空闲实例中运行。

[自动预留显存 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/180-reserved-vram-setter.json)

预览文本应包含 `vram-ok`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-reservedvram-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Set Reserved VRAM(GB) ⚙️`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Set Reserved VRAM(GB) ⚙️</summary>

工作流标识 `ReservedVRAMSetter`　·　菜单 `VRAM`

![Set Reserved VRAM(GB) ⚙️ · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `reserved` | `FLOAT` | 浮点数 |
| 必填 | `mode` | `COMBO` | `manual` / `auto` |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `auto_max_reserved` | `FLOAT` | 浮点数 |
| 必填 | `clean_gpu_before` | `BOOLEAN` | 布尔值 |
| 可选 | `anything` | `*` | 通配类型 |
| 输出 1 | `output` | `*` | 通配类型 |
| 输出 2 | `SEED` | `INT` | 整数 |
| 输出 3 | `Reserved(GB)` | `FLOAT` | 浮点数 |

可作为工作流执行终点。

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-reservedvram-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-ReservedVRAM](https://github.com/Windecay/ComfyUI-ReservedVRAM.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
