# ReservedVRAM

在执行流程中设置 ComfyUI 的显存预留量，给后续处理留出空间。节点可传递上游数据，并输出本次使用的预留值和种子。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/180-reserved-vram-setter.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["接入上游数据"] --> B["选择显存预留模式"] --> C["设定预留量或自动上限"] --> D["核对预留值并传递数据"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.4**　·　**1** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-reservedvram-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Set Reserved VRAM(GB) ⚙️**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Set Reserved VRAM(GB) ⚙️](#node-1) | `ReservedVRAMSetter` | 5 / 1 | `*` · `INT` · `FLOAT` |

<a name="node-1"></a>

### Set Reserved VRAM(GB) ⚙️

工作流标识 `ReservedVRAMSetter`　·　菜单 `VRAM`

```mermaid
flowchart LR
    N["Set Reserved VRAM(GB)"]
    A["reserved · FLOAT<br/>mode · COMBO<br/>seed · INT<br/>auto_max_reserved · FLOAT<br/>另有 1 项"] -->|必填| N
    B["anything · *"] -->|可选| N
    N -->|输出| Z["output · *<br/>SEED · INT<br/>Reserved(GB) · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
