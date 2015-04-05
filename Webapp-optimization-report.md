### Technologies used

* To test how optimized our webapp is, we used [Google PageSpeed](https://developers.google.com/speed/pagespeed/).
* Also chrome/firefox dev tools


### Before optimization
![before_1](http://kodu.ut.ee/~zen_mast/RestoBook/before_1.png)
![before_2](http://kodu.ut.ee/~zen_mast/RestoBook/before_2.png)
![before_3](http://kodu.ut.ee/~zen_mast/RestoBook/before_3.png)

### Work done

* Made javascript files load as needed, not all at once
* Added [smart resources reload](http://www.yiiframework.com/extension/yii2-resource-smart-load/), this makes webapp to only load necessary .js and .css files first time, if client already has those, they are not being reloaded. Due to this modification, first time loading may be slow, but latter are much faster.

### Result

![after_1](http://kodu.ut.ee/~zen_mast/RestoBook/after_1.png)
![after_2](http://kodu.ut.ee/~zen_mast/RestoBook/after_2.png)
![after_3](http://kodu.ut.ee/~zen_mast/RestoBook/after_3.png)

### Why some things weren't optimized

1. Render-blocking CSS wasn't solved due to the reason that most of our .css files are either third party (bootstrap, jquery etc.), or come along with third party widgets developed for this framework, and are automatically loaded and updated by dependency manager composer, so we don't mess with them.
Also, I was reassured that we don't do almost anything wrong after reading [this](http://stackoverflow.com/questions/18761251/eliminate-render-blocking-css-in-above-the-fold-content?rq=1)
1. Minimization of JavaScript and CSS isn't done due to the same reason. We don't mess with automatically updated third party .js and .css files, as far as our own .js scripts are considered, we coded them to be readable and understandable for ourselves, not for Google PageSpeed.
1. Server response-time may be that long because at the same time of dealing with optimization in parallel additional work with database is coded into project, so this gets dynamically changed.
