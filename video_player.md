I am talking about http://videojs.com/ here now.


You can not set `video#videojs` size in a .css file, you have to set `width&height` inline with the html, otherwise the videojs js file will set it for you, and put the value inline, thus whatever you do in .css will not work.
