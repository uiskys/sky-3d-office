# 公司 LOGO 和吉祥物放这里

把文件按下面的名字放进这个文件夹，然后运行 `python3 src/build.py` 重新构建，刷新页面就能看到。没放的位置不会显示任何东西。

| 文件名 | 要求 | 出现在哪里 |
| --- | --- | --- |
| `logo.png` | 透明底 PNG，横版，宽 1000 px 以上；用在浅色背景上 | ③ 入口地面（没有横版时也用在 ①④⑥） |
| `logo_wide.png` | 透明底 PNG，横版（图形在左、文字在右）；用在窄长的位置 | ① 左上角工具栏　④ 老板台正面　⑥ 中间悬浮 LED 环 |
| `mascot.png` | 透明底 PNG，吉祥物全身，竖版，高 1000 px 以上 | ⑤ 入口右侧的立牌，会一直转向镜头、轻轻浮动 |

想先看各个位置在哪：在网址后面加 `?slots`，例如 http://localhost:8080/?slots ，每个位置会显示带编号的虚线框。

中间大屏（原来的 ② 位）按要求不放文字和 LOGO，只放动态数据图形。

会议区和咖啡吧白色圆环上的白色立体字，由 `logo_wide.png` 自动生成：换了 LOGO 后依次运行 `python3 src/tools/brand_shapes.py`（字的轮廓 `logo_shapes.json`）和 `python3 src/tools/brand_outline.py`（字背后的光晕 `logo_outline.png`），再重新构建。
