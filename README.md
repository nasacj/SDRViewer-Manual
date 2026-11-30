# SDRViewer Manual · SDRViewer 使用手册

The user manual for SDRViewer, an RTL-SDR receiver app for iPhone and iPad, in Chinese and English.

SDRViewer（iPhone / iPad 上的 RTL-SDR 接收机）的使用手册，中英文两种语言。

**Read it online · 在线阅读：** https://nasacj.github.io/SDRViewer-Manual/ (English) · https://nasacj.github.io/SDRViewer-Manual/zh/ (中文)

## Editing · 修改

Pages are HTML fragments in `src/zh` and `src/en`; the first line of each is a comment
holding its title and summary. `tools/build.py` wraps them in the shared layout and
writes the site to `docs/`, which GitHub Pages serves.

```sh
python3 tools/build.py      # needs only Python 3
open docs/index.html        # preview
```

The list of pages and their order is `NAV` in `tools/build.py`. A page that exists in
only one language shows as "being written" in the other.

Screenshots go in `docs/img`. They are taken with demonstration data and example
addresses, and carry nothing personal.

The one exception is the APRS page, whose pictures use the public WA8LMF TNC Test CD
recording (about 25 minutes of 144.39 MHz traffic around Los Angeles, the standard test
recording for APRS decoders), so the callsigns and positions in them are that recording's.
The page says so at its foot. Transmit pictures use the placeholder callsign N0CALL.

APRS 页面是唯一的例外：截图用的是公开的 WA8LMF TNC 测试光盘录音（洛杉矶 144.39 MHz
约 25 分钟的流量，APRS 解调器的标准测试录音），里面的呼号和位置来自这段录音，页面末尾
有说明。发射相关的截图用占位呼号 N0CALL。
