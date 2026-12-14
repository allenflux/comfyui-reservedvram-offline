<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="ReservedVRAM · 为后续工作流步骤预留显存"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/180-reserved-vram-setter.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

在执行流程中设置 ComfyUI 的显存预留量，给后续处理留出空间。节点可传递上游数据，并输出本次使用的预留值和种子。

## 使用示例

![接入上游数据 → 选择显存预留模式 → 设定预留量或自动上限 → 核对预留值并传递数据](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**1** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-reservedvram-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Set Reserved VRAM(GB) ⚙️**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Set Reserved VRAM(GB) ⚙️](#node-1) | `ReservedVRAMSetter` | 5 / 1 | `*` · `INT` · `FLOAT` |

<a name="node-1"></a>

### Set Reserved VRAM(GB) ⚙️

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
