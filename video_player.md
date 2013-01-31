I am talking about http://videojs.com/ here now.

### Traps
1. You can not set `video#videojs` size in a .css file, you have to set `width&height` inline with the html, otherwise the videojs js file will set it for you, and put the value inline, thus whatever you do in .css will not work.

2. And do remember to load the js file for videojs, I just put `<script vjs...>` in the video player partial. and it works for me.