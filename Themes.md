# Themes for Kordian

### Table of contents
- [How to install](#how-to-install)
- [Create custom there](#create-your-own-theme)

### How to install
Place `theme.ini` file inside the `user://` directory. To do so you can use file archiver app such as [ZArchiver](https://play.google.com/store/apps/details?id=ru.zdevs.zarchiver).<br>
`user://` on Android is `Android/data/com.ampstudio.kordian/`.

### Create your own theme
This is the base structure of `theme.ini` file:
```ini
[colors]
accent=""
accent_dark=""
accent_light=""
border=""
hover=""
hover2=""
activated=""
disabled=""
url=""
text=""
text_grey=""
text_dark=""
background=""
background_panel=""
background_popup=""

[background]
image=""
alpha=1.0
```
You can copy it to use in your own theme file.<br>
- In `colors` section use HEX color codes (**Remember to remove the `#` sign!**)
- As background image use direct URL to this image.<br>
You can upload the image to [Imgur](https://imgur.com/upload) and then long-click (or right-click on desktop) the image then `Open image in new tab` and copy url. For example: https://i.imgur.com/sFeNOgW.jpg