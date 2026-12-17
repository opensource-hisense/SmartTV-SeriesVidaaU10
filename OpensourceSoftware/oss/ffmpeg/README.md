# ffmpeg

| 项目 | 内容 |
|---|---|
| 版本 | 4.4.9 |
| 协议 | GPL-2.0+（按 `--enable-gpl` 构建，启用 postproc） |
| 上游 | https://ffmpeg.org/releases/ |
| 源码包 | ffmpeg-4.4.9.tar.xz |
| 补丁 | patches/ 下 3 个（0002、0003、0004） |

构建选项：`--enable-gpl`，未启用 nonfree 和 version3；encoders、decoders、muxers、demuxers、filters 等均为 all。
导出库：libavcodec、libavdevice、libavfilter、libavformat、libavresample、libavutil、libpostproc、libswresample、libswscale。
