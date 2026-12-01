<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="https://farfarfun.com/brand/png/lockup-on-dark/drive-256.png">
    <img src="https://farfarfun.com/brand/png/lockup/drive-256.png"
         height="80" alt="farfarfun-drive">
  </picture>
</p>

## ☁️ farfarfun-drive

[farfarfun](https://github.com/farfarfun) 的**网盘 / 云存储产品线**，由主组织孵化成熟后独立为子组织。核心是一套统一的 `BaseDrive` 接口：以同一份代码操作 Google Drive、阿里云盘、百度网盘、115 网盘、夸克网盘、S3、WebDAV 等 20+ 种服务，切换网盘仅需更换驱动。

```python
from fundrive.drives import get_drive

drive = get_drive("lanzou")      # 替换为 "alipan" / "baidu" / "webdav" 等，其余代码不变
drive.login()                     # 凭据由 funsecret 统一管理
for f in drive.get_file_list("0"):
    print(f.name, f.size)
```

---

## 📦 仓库总览

### 核心框架

| 仓库 | 说明 | PyPI |
|------|------|------|
| <img src="https://farfarfun.com/brand/png/icon/fundrive-64.png" alt="" width="28"> [fundrive](https://github.com/farfarfun-drive/fundrive) | 统一的网盘操作接口框架，内置 20 个驱动，提供 `get_drive()` 工厂、`DriveFile` 模型与统一异常体系 | [![PyPI](https://img.shields.io/pypi/v/fundrive?style=flat-square)](https://pypi.org/project/fundrive/) |

### 独立驱动包

由主框架拆分或独立维护、单独发版的驱动包，统一使用 `fundrives.*` 命名空间，可按需安装并各自迭代：

| 仓库 | 网盘 | 导入路径 | PyPI |
|------|------|----------|------|
| [fundrive-alipan](https://github.com/farfarfun-drive/fundrive-alipan) | 阿里云盘 | `fundrives.alipan` | [![PyPI](https://img.shields.io/pypi/v/fundrive-alipan?style=flat-square)](https://pypi.org/project/fundrive-alipan/) |
| [fundrive-baidu](https://github.com/farfarfun-drive/fundrive-baidu) | 百度网盘 | `fundrives.baidu` | [![PyPI](https://img.shields.io/pypi/v/fundrive-baidu?style=flat-square)](https://pypi.org/project/fundrive-baidu/) |
| [fundrive-lanzou](https://github.com/farfarfun-drive/fundrive-lanzou) | 蓝奏云 | `fundrives.lanzou` | [![PyPI](https://img.shields.io/pypi/v/fundrive-lanzou?style=flat-square)](https://pypi.org/project/fundrive-lanzou/) |
| [fundrive-quark](https://github.com/farfarfun-drive/fundrive-quark) | 夸克网盘 | `fundrives.quark` | [![PyPI](https://img.shields.io/pypi/v/fundrive-quark?style=flat-square)](https://pypi.org/project/fundrive-quark/) |
| [fundrive-pan115](https://github.com/farfarfun-drive/fundrive-pan115) | 115 网盘 | `fundrives.pan115` | [![PyPI](https://img.shields.io/pypi/v/fundrive-pan115?style=flat-square)](https://pypi.org/project/fundrive-pan115/) |

### 蓝奏云专项

| 仓库 | 说明 |
|------|------|
| [funlanzou](https://github.com/farfarfun-drive/funlanzou) | 蓝奏云 Python SDK 与 PyQt6 桌面客户端，支持登录、上传下载、分享提取与回收站管理，并可突破上传格式与体积限制 |
| [lanzou-gui](https://github.com/farfarfun-drive/lanzou-gui) | 蓝奏云 GUI 的 fork 开发版本，上游已停止维护 |

### 开发编排、Agent 配置与占位仓库

| 仓库 | 说明 |
|------|------|
| [fundrive-dev](https://github.com/farfarfun-drive/fundrive-dev) | 以子模块方式聚合主框架与全部 5 个独立驱动包（共 6 个包），单次 clone 即可跨包联调与统一发布 |
| [fundrive-agents](https://github.com/farfarfun-drive/fundrive-agents) | 面向 AI Agent 的 `fundrive` 生态 `.agents` 配置与开发规范 Skill 仓库 |
| [fundrive-api](https://github.com/farfarfun-drive/fundrive-api) | 占位仓库，规划中的 HTTP API 形态，尚未启动开发 |
| [fundrive-web](https://github.com/farfarfun-drive/fundrive-web) | 占位仓库，规划中的 Web 界面形态，尚未启动开发 |
| [.github](https://github.com/farfarfun-drive/.github) | 本组织主页（`profile/README.md`）与公共配置 |

---

## 🚀 快速开始

```bash
# 仅安装框架（含本地文件系统、MediaFire、OpenXLab、天池等无额外依赖的驱动）
pip install fundrive

# 按需安装内置驱动的可选依赖
pip install "fundrive[google]" "fundrive[onedrive]" "fundrive[webdav]"

# 安装独立驱动包
pip install fundrive-alipan fundrive-quark fundrive-pan115
```

两类驱动的区别：**内置驱动**随 `fundrive` 统一发版，通过 `fundrive[<extra>]` 安装可选依赖，导入路径为 `fundrive.drives.<name>`；**独立驱动包**单独发版，导入路径为 `fundrives.<name>`。二者均可通过 `get_drive("<name>")` 获取（`fundrive-pan115` 亦提供完整独立的 115 客户端 API）。

## 🧰 支持的网盘

以下 20 个内置驱动均已通过「核心能力、高级能力、示例、规范」四项验收：

- **国际**：Google Drive、OneDrive、Dropbox、Amazon S3、pCloud、MediaFire、WebDAV
- **国内**：百度网盘、阿里云盘（Aligo / Open 双实现）、阿里云 OSS、蓝奏云、文叔叔
- **代码托管**：GitHub、Gitee
- **学术 / 数据集**：Zenodo、清华云盘、OpenXLab、天池
- **本地**：本地文件系统（用于测试并统一代码路径）

此外还提供独立发版的**夸克网盘**（`fundrive-quark`）与 **115 网盘**（`fundrive-pan115`）驱动。完整的驱动实现状态矩阵见 [fundrive README](https://github.com/farfarfun-drive/fundrive#支持的云存储服务)。

---

## 🗂️ 其他 farfarfun 组织

farfarfun 的新项目默认在主组织孵化，当某一方向的仓库数量与功能完整度达到一定规模后，即毕业并独立为子组织；规划阶段已确定为独立产品线或基础设施的，则直接建立子组织。

| 组织 | 产物 |
|------|------|
| <img src="https://farfarfun.com/brand/png/icon/farfarfun-64.png" alt="" width="24"> [farfarfun](https://github.com/farfarfun) | 主组织：通用 Python / Rust 工具链、`packages` 统一包源与新项目孵化 |
| <img src="https://farfarfun.com/brand/png/icon/funread-64.png" alt="" width="24"> [farfarfun-read](https://github.com/farfarfun-read) | 阅读与书源：FunRead（趣读）Android 原生阅读器、自托管全栈阅读服务与书源快照 |
| <img src="https://farfarfun.com/brand/png/icon/utools-64.png" alt="" width="24"> [farfarfun-utools](https://github.com/farfarfun-utools) | uTools 插件与启动器：15 款本地优先插件、Orbit 桌面启动器与 FunMobile 伴侣应用 |
| <img src="https://farfarfun.com/brand/png/icon/skill-64.png" alt="" width="24"> [farfarfun-skill](https://github.com/farfarfun-skill) | 自研 AI Agent Skill 源头：项目治理、服务工程与多语言开发规范 |
| <img src="https://farfarfun.com/brand/png/icon/skills-64.png" alt="" width="24"> [farfarfun-skills](https://github.com/farfarfun-skills) | Skill 聚合镜像：社区热门 Skill 与自研 Skill，每小时同步上游并镜像至 Gitee |
| <img src="https://farfarfun.com/brand/png/icon/action-64.png" alt="" width="24"> [farfarfun-action](https://github.com/farfarfun-action) | GitHub Actions 与开发者工具：跨平台镜像、fork 同步与 uTools 打包工具链 |
| <img src="https://farfarfun.com/brand/png/icon/game-64.png" alt="" width="24"> [farfarfun-game](https://github.com/farfarfun-game) | 游戏产品线：FunGame 多端客户端封装壳（iOS / Android / macOS / Linux） |

## 📞 联系

- 🌐 **官网**：[farfarfun.com](https://farfarfun.com)
- 📧 **Email**：farfarfun@qq.com
- 🐙 **GitHub**：[@farfarfun](https://github.com/farfarfun)
- 📦 **PyPI**：[niuliangtao](https://pypi.org/user/niuliangtao/)

---

<div align="center">

**🎯 一套 API，打通所有网盘 🎯**

</div>
