# 一笔码 · Yibi QR

[简体中文](#简体中文) · [English](#english) · [下载 HTML / Download HTML](./一笔码-离线手绘二维码.html)

Create a scannable, hand-drawn QR code in a single offline HTML file. Use automatic lettering or draw it yourself.

## 简体中文

一笔码是一个离线手绘二维码工具。输入网址和想展示的文字，页面会把字和涂鸦排进二维码，在笔画间保留扫码所需的黑白格心。也可以从格心底图开始，自己画一张。

<img src="./sample.png" alt="一笔码生成的英文单线手写示例，扫码内容为 HTTPS://EXAMPLE.COM" width="400">

上图由默认网址和「试试英文示例」直接生成。运行工具只需下载 HTML，示例图用于预览。

## 快速开始

**切换语言**　首次打开时，中文浏览器使用简体中文，其他语言的浏览器使用英文。点击右上角的 **English** 或 **中文** 即可切换。网址、展示文字、画稿和验证结果保持不变。浏览器允许本地存储时，会记住你的语言选择。

1. 下载 [一笔码 HTML](./一笔码-离线手绘二维码.html)，用 Chrome 或 Edge 打开本地文件。在 GitHub 上可以通过文件页的 **Download raw file** 下载。
2. 在「扫码网址」填入链接，再输入「展示文字」。扫码会读出网址，展示文字只出现在图上。
3. 选「随手写」或「粗头笔」试试圆头单线英文。点「换个写法」重新排版，点「试试英文示例」后可恢复原文。
4. 查看画布下方的验证结果，点「导出 PNG」保存。印刷或发布前，可以用打算支持的手机扫码实测。

字体、二维码编码器和扫码引擎均已嵌入 HTML。打开文件即可使用，无需安装、启动服务或联网。输入的网址与画稿在浏览器中处理。当前画稿仅保存在页面会话里，请在关闭或刷新前导出。

## 自动手写与自由涂鸦

| 模式 | 用法 |
| --- | --- |
| **自动手写** | 支持中英文混排，可用换行引导排版。提供随手写、粗头笔和速写三种笔迹，也可以直接在自动稿上补笔或擦改。 |
| **自由涂鸦** | 从定位图案和黑白格心开始，用鼠标、手指或触控笔绘画。可以开关格心辅助框，或淡显自动稿来描字。画笔支持粗细调节、橡皮擦、撤销与重做。 |
| **格心大小** | 手动调整格心宽度，或用「自动找最小」逐档寻找通过当前测试的最小候选值。100% 会显示完整方格。 |

两种模式各自保留画稿。成品 PNG 保留二维码外围四格白边，辅助框和灰色参考稿只在编辑时显示。自由涂鸦模式还可以单独下载带辅助框的练习纸。

## 工作原理

许多扫码器先通过定位图案估算网格，再读取每个模块中心附近的黑白信息。笔画可以穿过应为黑色的格心，也可以绕开应为白色的格心，格心之间的空间可以用来写字或画线。

一笔码会比较八种二维码掩码和多种断行方式。随手写和粗头笔用自绘的中心线表示英文字母、数字和部分标点。程序调整每个字的位置与长宽，按格心位置弯曲中心线，再用圆头笔描出笔画。中文和速写主要使用内嵌字体，按格心位置对字形做局部调整。

程序会寻找能穿过多个黑色格心的下划线，在短词周围安排强调线，用弧线、笑脸或小花容纳离字较远的格心。最后统一保护黑白格心和定位图案。较长的网址、复杂汉字或过密的排版仍可能留下零散小点。

### 怎样减少散点

- **用短网址**。如果出现「大写协议和域名」，点击后会改写网址栏里这两部分的大小写，路径、查询参数及片段保持原样。适用的链接可由字节模式改用更紧凑的字母数字模式。只有主动点击才会转换。
- **让二维码配合笔画**。此项默认开启。在 V1–V3 且有空余位时，程序保留网址数据和结束标记，选择适合笔画的填充位，再重新计算纠错码。此模式使用 L 级纠错和非标准填充。部分读码器可能要求标准填充。需要更高兼容性时请关闭此项，程序会使用标准填充，并在版本允许的范围内提高纠错等级。
- **用换行安排强调词**。开头可放几行短词，中间放一句主标题，结尾分行写域名。排版会参考换行，在空间不足时自动调整。局部不满意可以直接在画布上补笔，格心辅助框会标出还需调整的位置。

## 扫码验证

页面从成品像素解码，只有读到的内容与目标网址逐字一致才算通过。默认用 ZXing 检查原图、缩小图、旋转并轻微模糊的图，再用 jsQR 交叉检查。点击验证结果可以查看每一项。

浏览器内的模拟不能覆盖所有手机和打印条件。斜拍、纸张反光和图片压缩都会影响识别。如果扫描困难，可以增大格心、关闭自定义填充或缩短网址，再用目标设备实扫。

## 第三方代码与字体

| 内嵌组件 | 项目中的用途 | 上游许可证 |
| --- | --- | --- |
| [Nayuki QR Code Generator](https://www.nayuki.io/page/qr-code-generator-library) | 生成二维码矩阵 | MIT |
| [zxing-wasm 2.2.1](https://github.com/Sec-ant/zxing-wasm) | 浏览器中的 WebAssembly 扫码接口 | MIT |
| [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp/tree/c0a7c6cd2165457c721c58045edd22ffee9624e9) | 内嵌在 WebAssembly 中的扫码引擎 | Apache-2.0 |
| [jsQR 1.4.0](https://github.com/cozmo/jsQR) | 交叉验证与备用扫码 | Apache-2.0 |
| [小赖字体 3.126](https://github.com/lxgw/kose-font/releases/tag/v3.126)、[Patrick Hand](https://github.com/google/fonts/tree/main/ofl/patrickhand)、[Caveat](https://github.com/google/fonts/tree/main/ofl/caveat) | 离线手写字形。小赖字体使用常用字子集，Caveat 使用固定字重 | SIL Open Font License 1.1（OFL-1.1） |

许可证全文和版权声明见 HTML 页面右下角的「关于与开源许可」。分发或重新打包 HTML 时，请保留这些声明。MIT 组件须保留版权和许可声明。Apache-2.0 组件须随附许可文本，修改上游文件时须标明修改，并保留适用归属声明及上游随附的 `NOTICE` 声明。内嵌字体及子集继续遵循 OFL-1.1。[MIT](https://opensource.org/license/mit) · [Apache-2.0 第 4 节](https://www.apache.org/licenses/LICENSE-2.0#redistribution) · [OFL-1.1](https://openfontlicense.org/open-font-license-official-text/)

## 项目许可证

项目自有代码采用 [MIT 许可证](./LICENSE)，包括界面、排版、笔画调整、绘图和扫码验证流程。内嵌的第三方代码和字体按各自的许可证分发。

Copyright (c) 2026 奥易-ALLEasy

## 灵感

格心绘制参考了 [Lyra Rebane 的 QR Code Workshop](https://lyra.horse/tools/qr/) 和 [Noel Friedrich 的 DrawOnQR](https://www.noel-friedrich.de/hqr/drawonqr/)。单线笔迹和点线结合的构图受到 [Doodle QR](https://towhaiz.me/prototypes/doodle-qr) 启发。项目自行实现字母路径、排版和装饰算法，没有嵌入该演示的轨迹或脚本。关于让二维码配合图案的思路，可参阅 [Russ Cox 的 QArt Codes](https://research.swtch.com/qart)。

---

## English

Yibi QR turns a URL and a message into a hand-drawn QR code. Scanning returns the URL. The message appears in the artwork. The [sample image](./sample.png) uses the default URL and **Try a sample**.

### Quick start

1. [Download the HTML file](./一笔码-离线手绘二维码.html). On GitHub, use **Download raw file**. Open the saved file in Chrome or Edge. All fonts, encoders and scanners are included.
2. Choose **English** or **中文** in the top right. On first use, the interface opens in Simplified Chinese for Chinese browser locales and English otherwise. The browser remembers your choice when local storage is available. Switching languages preserves your text, URL, artwork and scan results.
3. Enter the **URL** and **Display text**. Try a short phrase and use line breaks to guide the layout. Choose a style or select **New layout** to try another arrangement.
4. Select the scan result to review the checks, then choose **Save PNG**. Test the image with a phone before printing or sharing.

The app works offline without installation or a local server. It processes the URL and drawing in your browser. Only the language preference is saved. Export your drawing before closing or refreshing the page.

### Drawing and editing

| Control | What it does |
| --- | --- |
| **Auto lettering** | Fits English, Chinese or mixed text around the QR patterns. Casual and Marker use round, single-line strokes for Latin letters and digits. Sketch uses a handwriting font. Draw or erase directly on the result. |
| **Free draw** | Draw through black dots and around white ones. Turn on **Guides**, trace a faint copy of the automatic lettering, or save a practice sheet. Each mode keeps its own drawing. |
| **Dot size** | Adjust the protected center of each square. **Find minimum** tests preset sizes from small to large. At 100% the full squares appear. |
| **Save PNG** | Exports the final image with a four-module white border. Guides and the tracing layer stay out of the export. |

Use **B** for the pen and **E** for the eraser. Press **Ctrl/⌘ + Z** to undo and **Ctrl/⌘ + Shift + Z** to redo.

### How it works

Many scanners use the corner patterns to locate the grid and sample near the center of each square. Yibi QR compares eight masks and several layouts, bends strokes toward dark centers and steers them around light ones. It uses underlines, accents and small drawings to incorporate leftover dots. Dense text and long URLs can still leave isolated marks.

- **Short URLs** leave more drawing space. Where available, **Uppercase scheme & host** can make the URL eligible for compact alphanumeric encoding. It changes only the scheme and host, and only when clicked. The path, query and fragment stay intact.
- **Fit QR dots to strokes** is on by default. For QR versions 1–3 with spare bits, it uses level L error correction and custom padding after the message terminator. It preserves the encoded URL and recalculates error correction. Turn it off for standard padding and the highest error correction level that fits the selected version.

### Scan checks

ZXing reads the original image, a smaller copy and a rotated, lightly blurred copy. jsQR provides a second check and serves as a fallback if ZXing is unavailable. Each check requires an exact URL match. Real cameras, print sizes and compression vary. If a phone struggles to scan, increase the dot size, turn off custom padding or shorten the URL.

### Licenses and credits

The original Yibi QR code is licensed under the [MIT License](./LICENSE). Copyright (c) 2026 奥易-ALLEasy. The bundled components retain their own licenses. Nayuki QR Code Generator and zxing-wasm use MIT. ZXing-C++ and jsQR use Apache-2.0. Xiaolai, Patrick Hand and Caveat use SIL OFL 1.1. See the [dependency table](#第三方代码与字体) for versions and upstream links. Keep the notices and license texts in **About & licenses** when redistributing the file.

Inspired by [Lyra Rebane’s QR Code Workshop](https://lyra.horse/tools/qr/), [DrawOnQR](https://www.noel-friedrich.de/hqr/drawonqr/) and [Doodle QR](https://towhaiz.me/prototypes/doodle-qr). Yibi QR has its own letter paths, layout and decoration algorithms. For background on fitting QR patterns to images, see [QArt Codes](https://research.swtch.com/qart).

[Back to 简体中文](#简体中文)
