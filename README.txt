BLB 圣诞元旦贺卡 2026（v3）— 使用说明
=========================================

一、文件
--------
1. BLB_Christmas_Card.html  互动 3D 贺卡（英文界面，单文件自包含可离线）
   · 公开访问：https://grheat.github.io/blb-holiday-card/
   · 3D 圣诞树 + 飘雪 + 星星 + 礼物；BLB logo 圆球挂在树顶星星正下方（低调不抢眼），
     树上另挂 9 个产品品类球：Allulose / Erythritol / Monk Fruit / Resistant Dextrin /
     Polydextrose / FOS / XOS / HMO / Modified Starch
   · 手势（点「Enable camera gestures」授权摄像头；左下角 Gesture Guide）：
       ✋ Open palm  → 点亮灯树        👌 OK sign → 星星变彩虹
       🙏 Prayer hands → 烟花 + Dream Come True      ✊ Fist → 全灭
   · 不影响用不了摄像头的人：点击 / 空格开关灯，7 秒无操作自动亮灯
2. BLB_Christmas_Card.gif   600x400 / 84 帧 / 12fps / 7 秒循环 / 约 1.65MB
3. BLB_Christmas_Card_hero.png    1200x860 静态高清图
4. BLB_Christmas_Card_600x400.png 600x400 静态图
5. email_card.html          邮件预览片段（GIF 已包超链接 + 提示语），浏览器打开全选复制进 Outlook

二、已上传的公开网址
----------------------
互动网页： https://grheat.github.io/blb-holiday-card/
（GitHub Pages，仓库 grheat/blb-holiday-card；网页和 GIF 都在上面）

三、放进邮件（Outlook 笔记本）
------------------------------
方法 A（最快）：打开 BLB_Christmas_Card/email_card.html（浏览器），Ctrl/⌘+A 全选 → 复制 →
  在 Outlook 新邮件正文里粘贴。会带出 600px GIF + 已加好的超链接 + 底部提示语，直接可发。
方法 B（自己插图）：把 BLB_Christmas_Card.gif 拖进 Outlook 正文（右键图片-大小，宽 600px）→
  选中图片 → 插入-链接（Ctrl/⌘+K）→ 粘贴 https://grheat.github.io/blb-holiday-card/
（Gmail / Apple Mail 同样支持；若客户邮箱默认不显示远程图片，点“显示图片”即可；
  用方法 B 本地附件插入的 GIF 则不受影响）

邮件正文建议（英文，可直接用）：

   Subject: Season's Greetings from BLB Bio-Tech USA 🎄

   Dear [Name],

   Wishing you a bright holiday season and a wonderful New Year!
   🎄 Click the card above to open the interactive version — allow your camera
   for a moment to light the tree with a wave of your hand.

   Warm wishes,
   Abigale Zuo
   BLB Bio-Tech USA

四、改样式 / 重新生成
----------------------
· 文案、产品名、颜色都在 template.html 里改，然后：
    python3 build.py   # 把 three.js + logo 内嵌进 BLB_Christmas_Card.html
    node gif.js        # 逐帧截图到 /tmp/blb_gif_frames
    ffmpeg -y -framerate 12 -i /tmp/blb_gif_frames/f_%03d.png -vf "split[s0][s1];[s0]palettegen=max_colors=96:stats_mode=diff[p];[s1][p]paletteuse=dither=bayer:bayer_scale=5:diff_mode=rectangle" -loop 0 BLB_Christmas_Card.gif
· 改完把所有文件拷到部署目录 /tmp/blb_deploy（index.html=新版 html），
  cd /tmp/blb_deploy && git add -A && git commit -m update && git push 即可更新网址。


五、音乐（网页版）
------------------
· 网页版自带背景音乐："We Wish You a Merry Christmas"（传统公版民谣旋律，用程序合成的八音盒音色 +
  轻铃铛，22 秒循环，80kbps 单声道 mp3 约 217KB，已 base64 内嵌进 HTML，离线可播）。
· 播放规则：浏览器不让网页自动出声，所以第一次点击页面（点树、空格、点 Enable camera gestures、
  点右上角 ♪ 都可以）时开始播；右上角 ♪ 圆钮可随时暂停/继续。
· 邮件 GIF 里加不了声音（Outlook/Gmail 会直接屏蔽音频，也不安全），所以声音只在点开后的互动网页里。
  邮件正文已经写了 "Click the card above to open the interactive version"，客户点开就能听到音乐。
· 换音乐：替换 assets/merry_christmas.mp3（建议 ≤250KB、可循环的 20-30 秒），再 python3 build.py 即可。
