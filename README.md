# python-for-win7

# Python 3.8.20 for Windows 7 (32位 & 64位绿色免安装版)

Python 官方自 **3.9** 起正式停止支持 Windows 7，且在 **3.8.10** 之后不再提供官方 Windows `.exe` 安装程序（3.8.11 ~ 3.8.20 仅发布源代码）。

本仓库收录了基于 [astral-sh/python-build-standalone](https://github.com/astral-sh/python-build-standalone) 预编译的 **Python 3.8.20**（3.8 系列最终安全维护版）Windows 绿色免安装构建包，解压即用，内置 `pip` 与标准 `python38.dll` 动态链接库，适合在 Windows 7 环境下直接运行或配合 PyInstaller 打包兼容 Win7 的应用程序。

---

## 📦 版本下载与选择

前往 **[Releases 页面](https://github.com/slok2024/python-for-win7/releases)** 选择对应系统架构的压缩包：

| 文件名 | 适用系统 | 特性说明 |
| :--- | :--- | :--- |
| `cpython-3.8.20+20240909-x86_64-pc-windows-msvc-shared-install_only.tar.gz` | **Windows 7 64位 (x64)** | 推荐 64 位系统使用，性能完整，支持大内存 |
| `cpython-3.8.20+20240909-i686-pc-windows-msvc-shared-install_only.tar.gz` | **Windows 7 32位 (x86)** | 兼容 32 位系统；用其打包的程序可同时在 32/64 位 Win7 上运行 |

> **说明**：所选版本均为 **`shared-install_only`** 构建，保留了独立的 `python38.dll`（与官方安装包结构一致），可正常支持 PyInstaller 打包及各类 C/C++ 扩展库调用。

---

## 🚀 使用方法

1. **解压文件**  
   使用 **7-Zip**、**WinRAR** 或 Bandizip 解压 `.tar.gz` 压缩包（注意：`.tar.gz` 需解压两次，先解压出 `.tar`，再解压出 `python` 文件夹），建议放置到纯英文路径下（例如 `C:\Python38`）。
2. **直接使用**  
   解压目录内的 `python.exe` 与 `Scripts\pip.exe` 均可直接运行：
   ```bat
   C:\Python38\python.exe --version
   C:\Python38\python.exe -m pip install --upgrade pip


   配置环境变量（可选）

如需在任意命令行窗口直接输入 python 或 pip，请将以下两个路径加入系统环境变量 Path 中：

C:\Python38

C:\Python38\Scripts

⚠️ Windows 7 运行前置要求
在老旧 Win7 环境中运行 Python 3.8，需确保系统满足以下条件，否则可能提示缺失 api-ms-win-core-path-l1-2-0.dll 或 ucrtbase.dll：

系统已升级至 Windows 7 Service Pack 1 (SP1)。

已安装系统更新补丁 KB2533623（或包含该补丁的 KB3063858）。

已安装通用 C 运行库 Universal C Runtime (KB2999226) 或 Microsoft Visual C++ 2015–2022 Redistributable。

🔗 致谢与构建来源
原始预编译构建产物来自：astral-sh/python-build-standalone (20240909)

本仓库仅做归档分流，方便国内及 Win7 开发者直接获取。

