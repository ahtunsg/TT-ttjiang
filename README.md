# TT酱

常驻托盘的 Windows 快速启动面板：固定 8×4 图标网格、双击 Ctrl 唤起、全盘文件搜索、截图离线 OCR 与表格识别。Rust + 原生 Win32 实现，零第三方 crate，单文件 exe 约 924 KB。

![TT酱 主面板](docs/main.png)

## 这是什么

- 托盘常驻，平时不占窗口。双击 Ctrl（或双击托盘图标）唤起面板，再按一次收起。
- 固定 8 列 × 4 行共 32 格，最后一格是「+ 添加」。磁贴可拖到任意格子，留空与互换都会记进 `shortcuts.json`。
- 「路径」框直接填网址即成为网页链接（`http(s)://` 或 `www.` 开头），点击时读注册表找到默认浏览器主程序直接启动，绕开「选择应用」弹窗。
- 搜索基于内置 Everything 索引服务，即输即出，支持多关键词、含路径匹配、按名称/类型/修改时间排序，结果行显示文件类型与修改时间；输入 `dx1234.56` 可直接得到人民币大写。
- 截图 `Ctrl+1` 框选后可复制图片、另存 PNG、识别文字或识别表格（TSV，可直接粘进 Excel / WPS）。
- 全程离线：OCR 模型和搜索引擎都随包提供，不联网、不上传任何内容。

## 4.6 更新

- 性能优化，功能与界面保持不变。OCR 输入张量不再复制，输出张量在回调内直接解码，识别改为常驻线程池；6 张回归图逐字一致，总耗时 1080 ms → 742 ms。
- 图标缓存复用，截屏与绘制减少拷贝与重复填充；搜索结果延迟读取元数据，只对当前可见行取类型与修改时间；截图保存改为直接编码 PNG。
- 移除未生效的配置字段（`ocr_language`、`image_format`、`ocr_engine`）与未使用代码。旧 `config.json` 里的这些键会被忽略，其余配置不变。
- 4.5 的失焦收起、搜索排序与列对齐、4.4 的唤醒修复全部保留。OCR 模型不变，从 4.5 升级只需替换 `TT酱.exe`；从 4.1 / 4.2 升级仍需成套替换 `ocr` 目录。

## 4.5 更新

- 面板失去焦点时自动收起（默认开启）。右键托盘图标 →「失去焦点时收起面板」可关闭，关掉后面板常驻；开关写在 `config.json` 的 `hide_on_blur`，立即生效。截图动作条、拖拽和对话框期间不会误收起。
- 文件搜索补齐排序 UI：结果区顶部「名称 / 类型 / 修改时间」表头可点击切换排序，再点一次切换升降序，表头与结果列对齐；结果行右侧显示文件类型与修改时间。排序键与方向写回配置，重启后保持。
- 性能优化：OCR 张量不再重复 clone；诊断环境变量改为只读一次；GDI 画刷/画笔与双缓冲 DC 按尺寸复用。6 张回归图逐字一致，OCR 总耗时 1751 ms → 1081 ms。
- 4.4 的托盘唤醒与副屏截图动作条修复保留。OCR 模型与 4.4 完全相同；从 4.3 / 4.4 升级只需替换 `TT酱.exe`，ocr 与 everything 目录不用动。从 4.1 / 4.2 升级仍需成套替换 `ocr\det.onnx`、`ocr\rec.onnx`、`ocr\keys.txt`。

## 4.4 更新

修复双击托盘图标或双击 Ctrl 唤起时，面板偶尔仍停留在最小化状态的问题：原实现先读 `IsIconic` 再决定是否 restore，最小化过渡期间读到的状态还是 false，结果只执行了不会取消最小化的 `SW_SHOW`。4.4 统一改为幂等的 `SW_RESTORE`，并新增 `--restore-test` 诊断分支做回归验证。

## 4.3 更新

OCR 改成混合配置：检测仍用官方 PP-OCRv6 small，识别换回 PP-OCRv6 tiny 并配对应字典。17 张回归图实测均值 537 ms → 270 ms、中位 448 ms → 217 ms，六列表格保持 36/36；发行包从 32.80 MiB 降到 19.08 MiB。前后处理参数（长边 1280、32px 网格、阈值 0.30/0.50、小表格自动放大）不变。

代价是少数字形相近的字比 4.2 的全 small 配置容易认错，生僻字覆盖回到 tiny 水平；全屏满文字截图仍需约 0.5 秒。同时把操作提示默认关闭：`config.json` 里 `show_toast` 设为 `false`。

升级注意：从 4.1 / 4.2 升级必须成套替换 `det.onnx`、`rec.onnx`、`keys.txt`，不能只覆盖 exe。程序启动时会核对识别模型的输出类别数与字典，混用会给出明确错误而不是输出乱码。

## 下载与运行

到「发行版」下载 `TTjiang-4.6-rust.zip`（19.09 MiB，解压后 34.18 MiB），解压到任意可写目录，双击 `TT酱.exe`。要求 Windows 10 1903+ / 11，64 位，无需安装任何运行时。

目录里的 `ocr\`、`everything\` 必须和 exe 放在一起，不要把 exe 单独拷走。首次搜索前需要安装一次索引服务（一次管理员授权）。完整操作说明见包内「使用说明.txt」。

## 从源码构建

```bash
# Rust stable-x86_64-pc-windows-gnu，无第三方依赖
cargo build --release
```

`build.rs` 会解析 `assets/app.ico` 并手写 `.rsrc` 节，不需要 windres 或任何构建脚本依赖。产物在 `target/release/ttjiang.exe`，发布时重命名为 `TT酱.exe`，并与 `ocr\`、`everything\` 两个运行时目录放在一起。

`ocr\` 目录内容（外部组件，不在本仓库里）：

```
det.onnx                  PP-OCRv6_small_det_onnx        9,880,512 B
rec.onnx                  PP-OCRv6 tiny rec               4,489,813 B
keys.txt                  tiny 配套字典（6904 行）        27,155 B
onnxruntime.dll            ONNX Runtime 1.20.1
msvcp140.dll 等             VC 运行库
```

## 目录

```
src\          17 个 Rust 源文件：Win32 绑定、双缓冲绘制、搜索框 EDIT 子控件、
              Everything IPC、OCR 前后处理、ORT 函数指针加载
assets\       app.ico（7 个尺寸）、logo.png
docs\         README 首图
tools\        开发期脚本：图标重建、离屏渲染、表格回归图生成
build.rs      .rsrc 资源节生成
```

## 许可与第三方组件

本仓库代码为 MIT，Copyright (c) 2026 ahtunsg，见 [LICENSE](LICENSE)。

- PP-OCRv6 ONNX 模型：PaddlePaddle，Apache-2.0。检测用 [small det](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_det_onnx)，识别用 v6 tiny rec（随 [RapidOCR](https://github.com/RapidAI/RapidOCR) 分发）。
- ONNX Runtime：Microsoft，MIT。
- Everything / ES / SDK3：voidtools，MIT，声明见发布包 `everything\LICENSE-*.txt`。

项目地址：https://gitee.com/ryansg/TT-ttjiang
