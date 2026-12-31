# 一笔码 · Yibi QR

[简体中文](#简体中文) · [English](#english) · [下载 HTML / Download HTML](./一笔码-离线手绘二维码.html)

Create a hand-drawn QR code in a single offline HTML file. Use automatic lettering or draw it yourself, then replay the strokes and save the result as a PNG, looping GIF or silent video.

## 简体中文

一笔码是一个离线手绘二维码工具。输入网址和想展示的文字，页面会把字和涂鸦排进二维码，在笔画间保留扫码所需的黑白格心。也可以从格心底图开始，自己画一张。

<img src="./handwriting.gif" alt="手写 2027 新年快乐，彩色烟花绽放后定格成可扫描的二维码" width="400">

等烟花落定，扫码就能打开本项目。也可以直接查看[静态二维码](./sample.png)。使用工具只需下载 HTML。

## 快速开始

**切换语言**　首次打开时，中文浏览器使用简体中文，其他语言的浏览器使用英文。点击右上角的 **English** 或 **中文** 即可切换。网址、展示文字、画稿和验证结果保持不变。浏览器允许本地存储时，会记住你的语言选择。

1. 下载 [一笔码 HTML](./一笔码-离线手绘二维码.html)，用 Chrome 或 Edge 打开本地文件。在 GitHub 上可以通过文件页的 **Download raw file** 下载。
2. 在「扫码网址」填入链接，再输入「展示文字」。扫码会读出网址，展示文字只出现在图上。
3. 选「随手写」或「粗头笔」试试圆头单线英文。有缩略图时，可以点选三种构图，查看各自的扫码结果。同一批构图各自保留手绘修改和撤销记录。点「换个写法」会替换这一批，请先导出想保留的画稿。
4. 查看画布下方的验证结果，点「导出 PNG」保存。印刷或发布前，可以用打算支持的手机扫码实测。

字体、二维码编码器和扫码引擎均已嵌入 HTML。打开文件即可使用，无需安装、启动服务或联网。输入的网址与画稿在浏览器中处理。当前画稿仅保存在页面会话里，请在关闭或刷新前导出。

## 自动手写与自由涂鸦

| 模式 | 用法 |
| --- | --- |
| **自动手写** | 支持中英文混排，可用换行引导排版。提供随手写、粗头笔和速写三种笔迹，也可以直接在自动稿上补笔或擦改。 |
| **自由涂鸦** | 从定位图案和黑白格心开始，用鼠标、手指或触控笔绘画。可以开关格心辅助框，或淡显自动稿来描字。画笔支持粗细调节、橡皮擦、撤销与重做。 |
| **格心大小** | 手动调整格心宽度，或用「自动找最小」逐档寻找通过当前测试的最小候选值。100% 会显示完整方格。清空画稿后，如果剩下的格心未通过验证，页面会尝试放大格心。撤销清空可恢复原尺寸。 |
| **精简散点** | 默认关闭。选「轻度」或「加强」后，自动稿可省去部分孤点和短划。两种模式都可以用橡皮擦优先指定黑点。打开「格心辅助」后，橙色虚线圈会标出省去的位置。 |

两种模式各自保留画稿。画布上方的「留白」可选 1、2 或 4 格，默认 2 格。选择后会重新验码，PNG、GIF 和视频都使用当前留白。1 格较紧凑，印刷或深色背景建议选 4 格。辅助框和灰色参考稿只在编辑时显示。自由涂鸦模式还可以单独下载带辅助框的练习纸。

## 手写动画

看看两种手写效果。页首的[新年烟花 GIF](./handwriting.gif) 用彩色笔画送祝福，[黑白手写邀请视频（MP4）](./handwriting.mp4) 用一封小信和一只猫邀请你来看项目。两个示例都可以在结尾扫码。

点画布下方的「播放手写」，文字会一笔笔写出，接着补上小图案、装饰线和剩余格心。可以暂停、拖动进度条或选择 0.5×、1×、1.5×、2×。点方形停止键或按 **Esc** 回到成品。自由涂鸦需要先画一笔，格心大小为 100% 时请先调小。

- 随手写和粗头笔里的单线英文字母、数字沿排版后的笔画路径写出。内置 9,574 个汉字的有序笔画。字形和动画共用同一组轨迹，在转折处减速、笔画之间提笔。未收录的字和其他字体字符会根据轮廓估算笔顺。
- 自己画的笔迹按落笔顺序回放，速度根据路径长度安排。擦除、撤销和精简散点的结果都会保留。辅助框和描摹底图不进动画。
- 选好速度，点「导出 GIF」直接生成循环动图。导出前会验证转成 GIF 调色板后的尾帧，识别失败会提示调整格心或留白。结尾停留 2.5 秒。再次点击按钮可取消。
- 支持录制的浏览器会显示「导出视频」。选好速度后点击，页面从头录制 1080 × 1080 的无声视频，优先保存为 MP4，也可自动使用 WebM。成品在结尾停留约 2.5 秒。请保持当前标签页可见，切到后台或修改画稿会取消录制。

**等写完再扫码。** 页面下方的验证结果针对静态成品，播放中导出的 PNG 也始终是完整成品。视频压缩和平台转码可能影响识别，分享前请用手机实扫视频尾帧。

<details>
<summary>新年彩蛋 🎆</summary>

在「自动手写」的「展示文字」里输入「新年快乐」或「Happy New Year」试试。文案中含有「新年」或「New Year」就能触发，英文不区分大小写。网址和扫码内容保持原样。

画稿生成后会自动放一次烟花。点「播放手写」，还可以看烟花随着最后几笔绽放。PNG 保留彩色手绘图，GIF 和视频保留动画。如果系统启用了减少动态效果，页面会跳过自动播放，仍可手动播放和导出。

</details>

## 工作原理

许多扫码器先通过定位图案估算网格，再读取每个模块中心附近的黑白信息。笔画可以穿过应为黑色的格心，也可以绕开应为白色的格心，格心之间的空间可以用来写字或画线。

一笔码会比较八种二维码掩码和多种断行方式。随手写和粗头笔用自绘的中心线表示英文字母、数字和部分标点。中文优先使用内置笔画数据，未收录字符使用字体，按格心位置对字形做局部调整。

在 V1–V4 的短文案中，程序会先按行调整手写字母的位置、宽高和基线，再轻微弯曲笔画。圆弧、直笔和字母内部的留白会受到额外保护。下划线可以穿过相邻两排的黑色格心。程序会试画几种完整构图，比较字母间距、独立小点和短线的数量，再选出成品。

当二维码不超过 33 × 33 格、展示文字不超过 74 个非空白字符且包含自绘笔画时，随手写和粗头笔会提供三种构图。程序根据空白区的黑白格心分布试排纸飞机、信封、小猫、流星等涂鸦。空间合适时，还会尝试用放射线突出一个短词。最后统一保护黑白格心和定位图案。较长的网址、复杂汉字或过密的排版仍可能留下零散小点。

### 怎样减少散点

- **用短网址**。如果出现「大写协议和域名」，点击后会改写网址栏里这两部分的大小写，路径、查询参数及片段保持原样。适用的链接可由字节模式改用更紧凑的字母数字模式。只有主动点击才会转换。
- **让二维码配合笔画**。此项默认开启。在 V1–V3 且有空余位时，程序保留网址数据和结束标记，选择适合笔画的填充位，再重新计算纠错码。此模式使用 L 级纠错和非标准填充。部分读码器可能要求标准填充。需要更高兼容性时请关闭此项，程序会使用标准填充，并在版本允许的范围内提高纠错等级。
- **用换行安排强调词**。开头可放几行短词，中间放一句主标题，结尾分行写域名。排版会参考换行，在空间不足时自动调整。局部不满意可以直接在画布上补笔，格心辅助框会标出还需调整的位置。

### 用多少纠错余量来精简

二维码按码字纠错。一个码字包含 8 位。同一码字内的多个格心读错，仍计作一个错误码字。每个纠错块单独计算额度，其他块的余量无法借用。可参阅 [DENSO WAVE 的纠错说明](https://www.qrcode.com/en/about/error_correction.html)和[分块表](https://www.thonky.com/qr-code-tutorial/error-correction-table)。

一笔码把黑点按所属码字分组，优先处理手动指定的点、孤点和零碎短划。定位、校正、时序、格式和版本信息不参与精简。设每块可纠正的错误码字上限为 t，「轻度」最多使用 t 的四分之一（向上取整），「加强」最多使用 t 的三分之二（向下取整）。例如 V3-L 有 15 个纠错码字，可纠正 7 个错误码字，两档分别最多占用 2 个和 4 个。

页面显示当前构图实际省去的格心数量和占用的码字数。验码失败时会尝试减轻精简或恢复格心。关闭精简会恢复所有受保护的格心，橡皮擦对手绘笔迹的修改可以用撤销恢复。100% 格心和练习纸始终使用完整矩阵。精简会减少应对污损、压缩和模糊的余量，建议先试轻度，并在实际使用尺寸下用手机验证。

## 扫码验证

页面从成品像素解码，只有读到的内容与目标网址逐字一致才算通过。默认用 ZXing 检查原图、缩小图、旋转并轻微模糊的图，再用 jsQR 交叉检查。精简实际移除黑点后，页面会额外验证一张按每格 5 像素缩放的小图，最小边长为 180 像素。自动稿使用圆头单线字时，程序还会在笔画收圆前补强保留的格心。点击验证结果可以查看每一项。

浏览器内的模拟不能覆盖所有手机和打印条件。斜拍、纸张反光和图片压缩都会影响识别。如果扫描困难，可以增大格心、关闭自定义填充或缩短网址，再用目标设备实扫。

## 第三方代码与字体

| 内嵌组件 | 项目中的用途 | 上游许可证 |
| --- | --- | --- |
| [Nayuki QR Code Generator](https://www.nayuki.io/page/qr-code-generator-library) | 生成二维码矩阵 | MIT |
| [zxing-wasm 2.2.1](https://github.com/Sec-ant/zxing-wasm) | 浏览器中的 WebAssembly 扫码接口 | MIT |
| [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp/tree/c0a7c6cd2165457c721c58045edd22ffee9624e9) | 内嵌在 WebAssembly 中的扫码引擎 | Apache-2.0 |
| [jsQR 1.4.0](https://github.com/cozmo/jsQR) | 交叉验证与备用扫码 | Apache-2.0 |
| [Hanzi Writer Data 2.0.1](https://github.com/chanind/hanzi-writer-data) | 汉字轨迹源自 [Make Me a Hanzi](https://github.com/skishore/makemeahanzi)。2026-12-30 提取、简化笔画中心线，转换纵坐标并量化为 8 位，作为 Yibi Stroke Medians 内嵌 | [Arphic Public License](https://raw.githubusercontent.com/chanind/hanzi-writer-data/master/ARPHICPL.TXT) |
| [小赖字体 3.126](https://github.com/lxgw/kose-font/releases/tag/v3.126)、[Patrick Hand](https://github.com/google/fonts/tree/main/ofl/patrickhand)、[Caveat](https://github.com/google/fonts/tree/main/ofl/caveat) | 离线手写字形。小赖字体使用常用字子集，Caveat 使用固定字重 | SIL Open Font License 1.1（OFL-1.1） |

许可证全文和版权声明见 HTML 页面右下角的「关于与开源许可」。分发或重新打包 HTML 时，请保留这些声明。MIT 组件须保留版权和许可声明。Apache-2.0 组件须随附许可文本，修改上游文件时须标明修改，并保留适用归属声明及上游随附的 `NOTICE` 声明。内嵌字体及子集继续遵循 OFL-1.1。[MIT](https://opensource.org/license/mit) · [Apache-2.0 第 4 节](https://www.apache.org/licenses/LICENSE-2.0#redistribution) · [OFL-1.1](https://openfontlicense.org/open-font-license-official-text/)

## 项目许可证

项目自有代码采用 [MIT 许可证](./LICENSE)，包括界面、排版、笔画调整、绘图和扫码验证流程。内嵌的第三方代码、汉字笔画数据和字体按各自的许可证分发。

Copyright (c) 2026 奥易-ALLEasy

## 灵感

格心绘制参考了 [Lyra Rebane 的 QR Code Workshop](https://lyra.horse/tools/qr/) 和 [Noel Friedrich 的 DrawOnQR](https://www.noel-friedrich.de/hqr/drawonqr/)。单线笔迹和点线结合的构图受到 [Doodle QR](https://towhaiz.me/prototypes/doodle-qr) 启发。项目自行实现字母路径、排版和装饰算法，没有嵌入该演示的轨迹或脚本。关于让二维码配合图案的思路，可参阅 [Russ Cox 的 QArt Codes](https://research.swtch.com/qart)。

---

## English

Yibi QR turns a URL and a message into a hand-drawn QR code.

<img src="./handwriting-en.gif" alt="A handwritten 2027 Happy New Year greeting with colorful fireworks that becomes a scannable QR code" width="400">

Wait for the fireworks to fade, then scan the final frame to open this project. You can also view the [Chinese greeting](./handwriting.gif), [still image](./sample.png) or [handwritten invitation (MP4)](./handwriting.mp4).

### Quick start

1. [Download the HTML file](./一笔码-离线手绘二维码.html). On GitHub, use **Download raw file**. Open the saved file in Chrome or Edge. All fonts, encoders and scanners are included.
2. Choose **English** or **中文** in the top right. On first use, the interface opens in Simplified Chinese for Chinese browser locales and English otherwise. The browser remembers your choice when local storage is available. Switching languages preserves your text, URL, artwork and scan results.
3. Enter the **URL** and **Display text**. Try a short phrase and use line breaks to guide the layout. When thumbnails appear, choose a design to preview and check it. Each design in this set keeps separate edits and undo history. Export your favorites before selecting **New layout** to replace the set.
4. Select the scan result to review the checks, then choose **Save PNG**. Test the image with a phone before printing or sharing.

The app works offline without installation or a local server. It processes the URL and drawing in your browser. Only the language preference is saved. Export your drawing before closing or refreshing the page.

### Drawing and editing

| Control | What it does |
| --- | --- |
| **Auto lettering** | Fits English, Chinese or mixed text around the QR patterns. Casual and Marker use round, single-line strokes for Latin letters and digits. Sketch uses a handwriting font. Draw or erase directly on the result. |
| **Free draw** | Draw through black dots and around white ones. Turn on **Guides**, trace a faint copy of the automatic lettering, or save a practice sheet. Each mode keeps its own drawing. |
| **Dot size** | Adjust the protected center of each square. **Find minimum** tests preset sizes from small to large. At 100% the full squares appear. If the bare dots fail a check after you clear the artwork, the app tries larger dots. Undo restores the previous size. |
| **Dot cleanup** | Off by default. Light and More can remove isolated dots and stray strokes from automatic lettering. In either mode, erase a dot to prioritize it. Guides mark omissions with orange rings. |
| **Margin** | Choose 1, 2 (default) or 4 cells. The app repeats its checks and applies the margin to PNG, GIF and video. For print or a dark background, choose 4 cells. |
| **Save PNG** | Exports the complete image with the selected margin. Guides and the tracing layer stay out of the export. |

Use **B** for the pen and **E** for the eraser. Press **Ctrl/⌘ + Z** to undo and **Ctrl/⌘ + Shift + Z** to redo.

### Handwriting animation

Select **Animate** below the canvas to watch the lettering, doodles and finishing dots appear. Pause, drag the timeline or choose 0.5×, 1×, 1.5× or 2×. Press **Esc** or select the square stop button to return to the artwork. Draw at least one stroke in Free draw and set Dot size below 100% to enable playback.

- Single-line letters and digits in Casual and Marker follow the fitted paths. The app uses ordered paths for 9,574 Chinese characters, easing at turns and lifting the pen between strokes. It estimates paths for other font glyphs from their outlines.
- Your own strokes play in drawing order, with timing based on path length. The animation respects erasing, undo and dot cleanup. It excludes guides and tracing layers.
- **Save GIF** generates a [looping GIF](./handwriting.gif) offline at the selected speed and holds the finished code for 2.5 seconds. It tests the final frame after converting it to the GIF color palette. If that fails, try a larger margin or dots. Click again to cancel.
- In supported browsers, **Save video** records a silent 1080 × 1080 video from the beginning at the selected speed. The browser uses MP4 when available or WebM as a fallback. The completed code stays on screen for about 2.5 seconds. Keep the tab visible. Switching away or editing the artwork cancels recording.

**Scan at the end.** The checks apply to the finished still image. Saving a PNG during playback always exports that image. Video compression and transcoding can affect scanning, so test the final frame on a phone before sharing.

<details>
<summary>New Year surprise 🎆</summary>

Try typing “Happy New Year” or “新年快乐” in the lettering field. Any message containing “新年” or “New Year” triggers the effect, regardless of capitalization. The QR code still opens the same URL.

Fireworks play once when the artwork is ready. Select **Animate** to watch them burst as you finish writing. PNG keeps the colorful illustration, while GIF and video include the animation. If your device requests reduced motion, automatic playback stays off. You can still play or export the animation.

</details>

### How it works

Many scanners use the corner patterns to locate the grid and sample near the center of each square. Yibi QR compares eight masks and several layouts. For short captions with hand-lettered characters on QR versions 1–4, it adjusts spacing and baselines across each line before bending individual strokes. This helps keep straight stems, round letters and the spaces inside them clear.

An underline can pick up dots from neighboring rows. For codes up to 33 × 33 modules and captions of up to 74 non-space characters containing at least one hand-lettered glyph, Casual and Marker offer three designs. The app fits paper planes, envelopes, cats, shooting stars and other drawings to the dots in the margins. It can also add rays around a short word. It protects black and white centers and locator patterns in the final image. Dense text and long URLs can still leave isolated marks.

- **Short URLs** leave more drawing space. Where available, **Uppercase scheme & host** can make the URL eligible for compact alphanumeric encoding. It changes only the scheme and host, and only when clicked. The path, query and fragment stay intact.
- **Fit QR dots to strokes** is on by default. For QR versions 1–3 with spare bits, it uses level L error correction and custom padding after the message terminator. It preserves the encoded URL and recalculates error correction. Turn it off for standard padding and the highest error correction level that fits the selected version.

### Error correction and dot cleanup

Several changed bits in one eight-bit codeword count as one codeword error. Each block has its own limit. See [DENSO WAVE’s explanation](https://www.qrcode.com/en/about/error_correction.html) and the [QR block table](https://www.thonky.com/qr-code-tutorial/error-correction-table).

The app groups removable dark dots by codeword. It protects finder, alignment, timing, format and version patterns. For a block that can correct t codeword errors, Light uses at most one quarter of t rounded up, and More uses at most two thirds rounded down. On V3-L these limits are 2 and 4 of the 7 correctable codewords.

The editor reports how many dots it removed and how many corrections they consume. If checks fail, it tries a lighter setting or restores the centers. Turning cleanup off restores the protected centers. Undo restores erased pen strokes. Practice sheets and 100% dot size always use the full matrix. Cleanup leaves less tolerance for blur and damage. Start with Light and test on a phone at the intended size.

### Scan checks

ZXing reads the original image, a smaller copy and a rotated, lightly blurred copy. jsQR provides a second check and serves as a fallback if ZXing is unavailable. When cleanup removes dots, an additional test uses a thumbnail at five pixels per module with a minimum width of 180 pixels. In rounded single-line lettering, the app reinforces the remaining centers before smoothing the strokes. Each check requires an exact URL match. Real cameras, print sizes and compression vary. If a phone struggles to scan, turn off cleanup, increase the dot size, turn off custom padding or shorten the URL.

### Licenses and credits

The original Yibi QR code is licensed under the [MIT License](./LICENSE). Copyright (c) 2026 奥易-ALLEasy. The bundled components retain their own licenses. Yibi Stroke Medians uses the Arphic Public License. On 2026-12-30 the ordered medians from Hanzi Writer Data 2.0.1 were extracted, simplified, flipped vertically and quantized to 8 bits. Nayuki QR Code Generator and zxing-wasm use MIT. ZXing-C++ and jsQR use Apache-2.0. Xiaolai, Patrick Hand and Caveat use SIL OFL 1.1. See the [dependency table](#第三方代码与字体) for versions and upstream links. Keep the notices and license texts in **About & licenses** when redistributing the file.

Inspired by [Lyra Rebane’s QR Code Workshop](https://lyra.horse/tools/qr/), [DrawOnQR](https://www.noel-friedrich.de/hqr/drawonqr/) and [Doodle QR](https://towhaiz.me/prototypes/doodle-qr). Yibi QR has its own letter paths, layout and decoration algorithms. For background on fitting QR patterns to images, see [QArt Codes](https://research.swtch.com/qart).

[Back to 简体中文](#简体中文)
