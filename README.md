<div align="center">
  <img src="./logo.png" width="76" alt="拾音检索器">
  <h1>拾音检索器 · Shiyin Audio Finder</h1>
  <p><strong>记得画面的感觉，想不起曲名？从场景、情绪和节奏开始找。</strong></p>
  <p>面向视频创作者的本地 AI 音频检索工具，自动分类、打标签，帮你从海量素材中选出合适的音乐。</p>
  <p><a href="https://github.com/yubaooo/Shiyin-Audio-Finder/releases/latest/download/Shiyin-Windows.zip"><strong>↓ 下载 Windows 便携版</strong></a>　 ·　 <a href="https://github.com/yubaooo/Shiyin-Audio-Finder/releases">版本记录</a></p>
  <p>Windows 10 / 11 x64　 ·　 解压即用　 ·　 音频在本机分析</p>
</div>

![拾音检索器界面，左侧选择分类，右侧通过波形和切入点试听](./shiyin.png)

<sub>界面示例 · 使用演示曲目和模拟分析数据，软件不附带音乐素材。</sub>

## 给一场追逐戏找配乐

1. **缩小范围**　勾选「紧张追逐」和「快速」。画面里有对白时，再选「仅看纯音乐」。
2. **跳到关键段落**　点击推荐切入点，试听鼓点进入或弦乐推高的那一刻。找到合适的位置就加个标记。
3. **放进时间线**　按住曲名拖到支持文件拖放的剪辑软件，再按标记的位置对齐画面。

## 第一次使用

完整解压 **Shiyin-Windows.zip**，双击解压目录中的启动程序。点击「导入音乐」，关联已有的素材目录。拾音检索器会读取子文件夹，音乐仍留在原处。首次分析需要一些时间，已出现的曲目可以先试听。

| 你想做什么 | 在拾音检索器里怎么做 |
| --- | --- |
| 找适合回忆片段的钢琴曲 | 组合「遗憾回忆」「钢琴」「慢速」 |
| 只找某几个项目的素材 | 在「全部音频」中多选来源目录 |
| 让常用标签排在前面 | 拖动分组或标签排序，右键隐藏不用的标签 |
| 找到换了名字的重复音乐 | 打开「检查」，查看音频相同或指纹一致的记录，处理前先核对 |

## 常见问题

**必须联网吗？** 音乐分析和检索在本机完成。检查新版需要访问 GitHub，可在「设置 → 版本与更新」关闭自动检查。

**打开软件时曲库为空？** 首次启动需要导入自己的音乐。请保留解压目录中的全部文件。运行需要 Microsoft Edge WebView2 Runtime 和 .NET Framework 4.8。

**分类不准确怎么办？** 自动标签和切入点仅供参考。点击曲目右侧的「更多」即可查看和编辑。

## 第三方软件与许可

拾音检索器使用 [FFmpeg](https://ffmpeg.org/) 独立命令行工具处理音频，适用 [GNU LGPL 2.1 或更高版本](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html)。[v1.0.0 完整发行包](https://github.com/yubaooo/Shiyin-Audio-Finder/releases/download/v1.0.0/Shiyin-Windows.zip) 的 runtime/media 目录包含 FFmpeg 8.1.4 对应源码、构建脚本和替换说明。

感谢 Google YAMNet、ONNX Runtime、NumPy、Python、Lucide 等项目及贡献者。各组件适用各自的许可，详见「设置 → 第三方开源声明」。

## 反馈

欢迎通过邮箱 [zihaobao@foxmail.com](mailto:zihaobao@foxmail.com) 反馈问题或提出建议。
