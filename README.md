# MTA Freeroam Menu

<p>
  <img src="https://img.shields.io/badge/MTA%3ASA-resource-C8F58A?style=flat-square&labelColor=0C120E" alt="MTA:SA resource"/>
  <img src="https://img.shields.io/badge/Lua-client%20%2B%20server-C8F58A?style=flat-square&labelColor=0C120E&logo=lua&logoColor=C8F58A" alt="Lua"/>
  <img src="https://img.shields.io/badge/UI-HTML%20%2F%20CSS-C8F58A?style=flat-square&labelColor=0C120E" alt="HTML UI"/>
</p>

<div dir="rtl">

قائمة freeroam لخوادم **Multi Theft Auto: San Andreas**. الواجهة مبنية بـ HTML وCSS، وتظهر داخل اللعبة عبر متصفح CEF، مع Lua على جهتي العميل والخادم.

![قائمة freeroam](https://user-images.githubusercontent.com/60513427/224580932-f3d5a8b2-4262-4ea8-bd8e-b91312ebb009.png)

## التثبيت

</div>

1. انسخ هذا المجلد إلى مجلد <span dir="ltr">`mods/deathmatch/resources/`</span> في خادمك، مثلا باسم <span dir="ltr">`[gameplay]/freeroam-menu`</span>.
2. شغّله من console الخادم:

```
refresh
start freeroam-menu
```

3. أضف <span dir="ltr">`<resource src="freeroam-menu" startup="1" />`</span> إلى `mtaserver.conf` ليعمل تلقائيا مع تشغيل الخادم.

<div dir="rtl">

## الملفات

| الملف | دوره |
|---:|---:|
| `meta.xml` | ملف تعريف الـ resource |
| `s.lua` | منطق الخادم |
| `c.lua`، `root.lua` | منطق جهة العميل (client) والمتصفح داخل اللعبة |
| `index.html`، `style.css`، `MyFont.ttf` | واجهة القائمة |

## المطور

من تطوير **Riyadh Alotaibi** ([@RiyadhAlotaibi](https://github.com/RiyadhAlotaibi)). حسابه على Discord: <span dir="ltr">`R2.`</span>

</div>
