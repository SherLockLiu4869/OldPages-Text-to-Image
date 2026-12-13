# 舊頁

把喜欢的句子排在一张旧纸上。选一张纸，摆好标题、正文和落款，再给纸面添一道折痕，或让墨迹淡一点。

[打开舊頁](https://sherlockliu4869.github.io/OldPages-Text-to-Image/) · [下载项目和字体](https://github.com/SherLockLiu4869/OldPages-Text-to-Image/archive/refs/heads/main.zip)

![米黄纸叠加折痕、水痕与旧斑的排版示例](assets/preview.png)

## 做一张书摘

1. 选择横幅、方形或竖版，也可以直接输入画纸宽高。
2. 在编辑区输入文字。双击画纸空白处或点「添加文本」另起一段。每段都能单独设置字体、字号、字距和行高。
3. 拖动文字定位，或选中画纸后按方向键微调。按住 Shift 可一次移动 10 像素。拖到画纸下方的删除区再松手即可删除，误删可点「撤销」。
4. 点选折痕、水痕、布纹、帘纹或旧斑，自由叠加并分别调节深浅。「随机一款」重新选一种底纹，「换一张」保留组合与深浅，只改变纹理细节。关闭底纹开关可对比原纸。
5. 调整缺墨、毛边和纸背透印。点「复制图片」直接粘贴到其他应用，或点「保存 PNG」下载文件。浏览器限制剪贴板写入时，可以在弹出的图片上右键或长按复制。

## 字体与插画

「明体」优先选用浏览器能识别的本机蘭陽明體。未安装时使用 Noto Serif TC，缺字由 Noto Serif SC 子集补齐。也可以点「载入本机字体」，从设备选择有权使用的字体文件。载入后，所有使用「明体」的段落都会更新。其余五款字体取自系统，在不同设备上可能有差异。

随项目提供的两个字库来自 [Noto CJK Serif](https://github.com/notofonts/noto-cjk/tree/main/Serif)，包括转为 WOFF2 的 Noto Serif TC Regular，以及从 Noto Serif SC Regular 提取的补字子集 Old Pages Extra。详见 [SIL Open Font License 1.1](assets/OFL.txt)。项目不包含蘭陽明體的字体文件。

木刻猫和翻书动画使用内嵌 SVG、CSS 和 JavaScript 绘制。系统开启「减少动态效果」时，动画会停下。画布只导出纸张和排好的文字。

## 本地运行

解压项目并保留 `assets` 目录。在项目目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，用浏览器打开 [本机页面](http://127.0.0.1:8000/)。页面代码位于 [index.html](index.html)，无需构建。纸张、底纹和油墨由 Canvas 绘制，首次选择「明体」时才读取项目中的字库。

编辑内容只在当前页面处理。应用不会上传文稿、图片或本机字体，也不会自动保存草稿。请在刷新或关闭页面前导出成品。
