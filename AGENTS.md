# 项目约定

本仓库是小狼毫（Weasel）的 Windows mod 分支。改动应保持聚焦，避免无关格式化、依赖升级和临时文件混入。

## Git 与交付

- 提交标题使用凝练的中文，与官方 develop 分支区分；需要说明原因、验证结果或未验证项时，在正文补充。
- 仅在用户明确要求时提交。用户要求提交时默认只创建本地 commit，不推送；不得擅自创建提交、标签或推送远程。
- 保持线性历史。用户要求整理历史时，合并中间过程提交，只保留能代表最终变更的总结性提交。
- 提交前检查 `git status` 和暂存差异，按精确路径确认范围。`.cache/`、工具目录、`env.bat`、下载的压缩包、编译产物和临时脚本不得混入提交。
- 项目文档只记录提交历史中没有的长期约定、背景原因和构建规则，不写过程性流水账或逐文件变更清单。
- 修改源码时沿用原文件编码、缩进和换行风格，不做无关的大面积编码转换或格式化。补丁文件保持 LF，`build-rime.bat` 保持 CRLF。

## librime 与插件

- 克隆后必须递归初始化子模块；不要使用 `--remote` 随意跟随分支头。librime 核心及其嵌套依赖的版本由固定 gitlink 共同确定。
- librime 当前固定为 1.18.0（`1c0a468e7fff2b2763400abe1e892ed66d08b00e`）；升级时需同步核对核心依赖和行为补丁。
- `patches/` 中的行为补丁必须可重复应用：未应用则应用，已应用则跳过，无法应用则终止并提示。不得通过强制 reset、checkout 或清理工作树覆盖用户对 librime 的手动修改。
- 自编译版本保留官方 Windows 发布包默认的 Lua、Octagram、Predict 能力；插件和 Lua thirdparty 由根仓库 gitlink 固定。不要引入无关的 Snappy、旧 glog 配置或 Android 专用补丁。
- 当前日志使用 librime 内置并固定版本的 spdlog，不再需要 glog。OpenCC 1.4.2 沿用 librime 官方默认的 bundled Marisa 构建路径，不要在未验证的情况下切换到其不完整的 `USE_SYSTEM_MARISA` 分支。
- `get-rime.ps1` 下载的是官方预编译包，不含本仓库补丁；本地定制构建默认使用 `build-rime.bat`。

## 构建与验证

- 用户通常自行处理编译，不要求代理自动执行完整编译。可以进行静态检查、补丁应用检查和脚本参数检查；未实际编译时必须明确说明，不得声称构建或链接已通过。
- 本地编译需要 Visual Studio 2022 或更新版本的 C++/ATL/MFC 工具链、CMake 3.25+、Python 3、Git 和 Boost。在 Developer Command Prompt 中运行 `build-rime.bat`，可按架构单独构建。
- x64 与 Win32 的 CMake 构建目录、依赖安装前缀和 dist 前缀必须隔离。产物复制保持原有落点：公共头文件到 `include/`，x64 到 `lib64/` 与 `output/`，Win32 到 `lib/` 与 `output/Win32/`，OpenCC 数据到 `output/data/opencc/`。
- CI 缓存键必须覆盖 librime、全部插件 gitlink、补丁和构建脚本；架构之间不得共用会相互污染的产物。
- 涉及 librime 的修改，实际构建后应检查两个架构的 DLL/LIB、PDB、OpenCC 配置与词典是否齐全，并按需验证插件加载、保存选项恢复、配置变更部署和简繁转换。
