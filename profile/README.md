# Terrazzo Panel

**一个跨平台的桌面面板宿主，以及围绕它的 WebAssembly 插件生态。**

宿主由**主界面**（主线程的窗口，管插件与面板）与**桌面面板**（挂到桌面上的插件）组成；插件是编译成
WebAssembly 组件的独立程序，没有 socket、没有文件系统、没有环境变量 —— 一切特权都经由宿主显式授予。

[![panel-host](https://img.shields.io/github/v/release/terrazzo-works/panel-host?include_prereleases&label=panel-host&color=4b8bbe)](https://github.com/terrazzo-works/panel-host/releases)
[![panel-spec](https://img.shields.io/github/v/release/terrazzo-works/panel-spec?include_prereleases&label=panel-spec&color=4b8bbe)](https://github.com/terrazzo-works/panel-spec/releases)
[![panel-sdk-rust](https://img.shields.io/github/v/release/terrazzo-works/panel-sdk-rust?include_prereleases&label=panel-sdk-rust&color=4b8bbe)](https://github.com/terrazzo-works/panel-sdk-rust/releases)
[![panel-examples](https://img.shields.io/github/v/release/terrazzo-works/panel-examples?include_prereleases&label=panel-examples&color=4b8bbe)](https://github.com/terrazzo-works/panel-examples/releases)

```mermaid
flowchart LR
    subgraph Plugins["插件 · Wasm 组件"]
        G["gotify-inbox"]
        F["（你写的插件）"]
    end

    subgraph Host["panel-host · Rust + Iced 0.14"]
        SCH["scheduler<br/>Unloaded → Running → Idle → Faulted"]
        RT["runtime · Wasmtime 48<br/>每次调用新建 Store"]
        REN["renderer<br/>Node → 控件"]
    end

    SPEC["panel-spec<br/>terrazzo-works:plugin@2.0.0"]
    KC[("OS keychain")]
    NET["HTTP allowlist"]

    G -- "render()" --> RT
    F -- "render()" --> RT
    SCH -- "到期调度" --> RT
    RT -- "ui tree" --> REN
    RT -- "get-credential" --> KC
    RT -- "http-get" --> NET
    SPEC -. "wit-bindgen 生成绑定" .-> RT
    SPEC -. "wit-bindgen 生成绑定" .-> Plugins
```

## 仓库

| 仓库 | 内容 | 语言 |
| --- | --- | --- |
| [panel-spec](https://github.com/terrazzo-works/panel-spec) | **契约层**：WIT 接口（`terrazzo-works:plugin@2.0.0`）+ `plugin.json` 的 JSON Schema | WIT / JSON Schema |
| [panel-host](https://github.com/terrazzo-works/panel-host) | **宿主**：透明无边框面板窗口、Wasmtime 沙箱、调度器、渲染器、插件配置与凭据 | Rust |
| [panel-sdk-rust](https://github.com/terrazzo-works/panel-sdk-rust) | **Rust 插件 SDK**：编译期从 WIT 生成绑定，`export_plugin!` 一行导出 | Rust |
| [panel-examples](https://github.com/terrazzo-works/panel-examples) | **示例插件**：`github-status`（`row`/`column`/`grid` 嵌套仪表盘）、`gotify-inbox`（可配置、走 keychain 凭据） | Rust → Wasm |
| [.github](https://github.com/terrazzo-works/.github) | 组织主页（就是这个页面） | Markdown |

契约是唯一事实来源：宿主和三套 SDK 的 `Node`/`Ui` 都由同一份 WIT 生成，SDK 里**不允许**手写副本。
`panel-host` 内置 `scripts/sync-wit.sh --check`，vendored WIT 与 `panel-spec` 漂移会直接让 CI 失败。

## 快速开始

**支持平台**：Linux（X11 / Wayland）、Windows 10+、macOS（Intel / Apple Silicon）。
Release 里的二进制**全部由 GitHub 的 `ubuntu-latest` runner 交叉编译**：Linux 原生、
Windows 走 `cargo-xwin`（MSVC CRT/SDK + clang-cl）。macOS 需要 Apple SDK（framework 的 `.tbd`
只存在于 Xcode SDK 里），不在 CI 产出，本地 `cargo build --release` 即可。
见 [panel-host releases](https://github.com/terrazzo-works/panel-host/releases)。

```bash
# 1) 宿主（Linux 需要 X11 或 Wayland 会话）
git clone https://github.com/terrazzo-works/panel-host
cd panel-host && cargo run

# 2) 示例插件
git clone https://github.com/terrazzo-works/panel-examples
git clone https://github.com/terrazzo-works/panel-sdk-rust   # 兄弟目录（path 依赖）
cd panel-examples && ./scripts/build-plugin.sh gotify-inbox

# 3) 安装到宿主
mkdir -p ~/.local/share/terrazzo/plugins/gotify-inbox
cp gotify-inbox/{plugin.json,plugin.wasm} ~/.local/share/terrazzo/plugins/gotify-inbox/
```

在主界面插件列表里点「设置」填 `Gotify Base URL` 与 `Gotify Application Token`。Token 只进 **OS keychain**，
永远不会出现在 `plugin.json`、设置 JSON 或插件源码里。

## 交互

宿主是**单进程、单事件循环**：主界面属于主线程，面板是同进程里由主界面打开的窗口，
所以**主界面退出，面板一起退出**。

- **主界面**（所有平台都无边框，自绘标题栏；默认关掉即退出，可改成「✕ 收进右下角的系统栏图标」）：
  **插件 / 面板 / 设置三个 tab** —— 管理插件（启用/禁用/配置）、**插件安装**（链接 / 压缩包 / 目录，
  独立弹窗 + 后台下载与解包），添加面板并**选择面板类型**（弹窗；轮播 / 堆叠，类型由 `PanelKind`
  注册表提供、可扩展），挂载/取下面板，给每个面板分配插件，
  设面板**层级**（最上层 / 最下层），以及在设置里调**外观（白天 / 夜晚 / 跟随系统）**、**开机启动 / 静默启动 / 关闭行为**；
  外观对主界面和所有面板同时生效；
- **面板**（面板 = 挂上去的插件；每个面板一个无边框、透明窗口）：只有 `↻` 刷新与 `✥` 编辑模式，
  **面板上没有任何按钮**（除非插件自己渲染）：进入「编辑」后标题栏才是拖动区、拉边/拉角才可缩放，
  挂载/编辑/删除、透明度与插件分配都在主界面里调。面板**不提供关闭/最小化** —— 它是主界面打开的附属窗口，
  挂载/取下与隐藏/显示都在主界面完成，主界面关闭即全部退出。

首次启动只开主界面，**没有默认面板**：所有面板都是用户添加的。尺寸、位置、透明度、层级随面板持久化，
取下再挂载按保存值重建；Wayland 上客户端拿不到窗口坐标，位置交由合成器决定。

## 插件模型
插件是一个 WebAssembly **组件**，只导出一个函数：

```wit
world panel-plugin {
    import host;
    export plugin;
}

interface plugin {
    use types.{ui};
    render: func() -> ui;
}
```

`ui` 是**一棵只有一个根节点的树**。因为 WIT 不支持递归类型，嵌套用「扁平 arena + 索引」
表达：`ui.root` 指向根节点，容器的 `children: list<u32>` 指向子节点索引。

```wit
variant node {
    text(string), %list(list<string>), badge(badge-view), divider,
    row(layout), column(layout), grid(grid-layout),   // layout { children, gap, align }
}
record ui { root: u32, nodes: list<node> }
```

| `node` | 语义 |
| --- | --- |
| `text(string)` | 文本 |
| `%list(list<string>)` | 项目符号列表 |
| `badge(badge-view)` | 状态徽章（`ok` / `warn` / `error`）+ 文案 |
| `divider` | 水平分隔线 |
| `row` / `column` / `grid` | 容器，可任意嵌套（`row` → `column` → `grid` …） |

插件**只声明结构**，颜色、圆角、玻璃质感、间距标度全由宿主决定；宿主再把多棵树放进
面板做二次组合（一个面板可承载一个或多个插件）。`row`/`column`/`grid` 让插件能写出
真正的仪表盘，而不是只能平铺三条文案。

`plugin.json` 声明插件**需要什么**（从不声明**值**）：

```json
{
  "id": "works.terrazzo.gotify-inbox",
  "version": "0.0.1",
  "api_version": "2.0",
  "entry": "plugin.wasm",
  "trigger": { "type": "interval", "seconds": 60 },
  "limits": { "memory_mib": 32, "timeout_ms": 5000, "fuel": 200000000 },
  "credentials": [{ "key": "gotify.token", "label": "Gotify Application Token" }],
  "config": { "properties": { "base_url": { "type": "string", "title": "Gotify Base URL" } } }
}
```

## 安全模型

- **每次 `render` 一个全新 `Store`**：线性内存、fuel、epoch deadline 全部重新授予，实例用完即弃。
- **三重预算**：`memory_mib`（`StoreLimits`）、`fuel`（指令数）、`timeout_ms`（epoch 中断）。
  触发即进入 `Faulted`，按 1s×2ⁿ（上限 60s）退避重试。
- **无环境权限**：插件组件只 import `terrazzo-works:plugin/{types,host}`。
  构建目标因此是 `wasm32-unknown-unknown` 而不是 `wasm32-wasip1` —— 后者会把
  `wasi:cli/*`、`wasi:filesystem/*` 带进组件，那是宿主刻意不提供的能力。
- **凭据**：由宿主从 OS keychain（`secret-tool` / `security`）读取后经 `get-credential` 交给插件；
  没有 keychain 时退回内存存储并告警，**绝不落盘**。
- **网络**：`http-get` 只允许 `base_url` 的主机与 `allow_http_hosts` 白名单。
- **路径**：`entry` 必须是包内相对 `.wasm`，禁止绝对路径与 `..`。

## 发版

**tag 即发版**：推送 tag 后由各仓的 `.github/workflows/release.yml` 校验 → 测试 → 构建 → 创建 Release，
说明自动汇总「上一基线 → 当前 tag」之间的 PR 与 commits。

| 类型 | tag | 基线 |
| --- | --- | --- |
| 预览版 | `vX.Y.Z-preview.N` | 最近的任意 tag；打在 `main`；prerelease |
| 正式版 | `vX.Y.0` | 上一个正式/补丁版（等于汇总整个预览期） |
| 补丁版 | `vX.Y.Z`（Z≥1） | 上一个正式/补丁版；要求 `vX.Y.0` 已存在 |

预览号**不得零填充**（`preview.010` 违反 SemVer，会被 `scripts/release-info.sh` 拒绝，
也会让该版本对 `--update` 不可见）。GitHub 的 Releases 列表按 tag 名字典序展示，
`preview.10` 排在 `preview.9` 下面是正常的 —— 选版一律按语义化版本比较。

预览版会在对应正式版发布满 14 天后由 `prune-previews` 每日清理。

## 许可证

MIT。见各仓库 `LICENSE`。
