the ffmpeg in ubuntu repo does not really transcode the MS formats to real MP4, so I need to compile myself.

If I check elsa.mp4 with `ffmpeg -i else.mp4` I see the video encoding is `mpeg4 (Simple Profile)`, you can not play this format in chrome. That [I install the real ffmpeg](https://gist.github.com/happypeter/5581441)

    ffmpeg -i elsa.mp4 new_elsa.mp4

then the new_elsa.mp4 file has the `h246` video encoding as all my .mov files, and of course it then works in the browser.

### other resources

- [ffmpeg_compress.sh](https://gist.github.com/happypeter/5581495)