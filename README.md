# Zilux2 × Folia 模组源码

Folia / Folium 1 的六个歌词样式模组，渲染来自 Zilux2 的真实引擎，不是仿写。每个模组目录都包含完整安装文件、五语界面、自定义设置面板、对应源码与预览图。

| 目录 | 模组 | 说明 |
| --- | --- | --- |
| [`mods/zhaixing`](mods/zhaixing) | 摘星 Stargazing | 银河星尘聚字；10 项上游参数 + 透明背景；宿主字体 / `wordColors` |
| [`mods/pixel-journey`](mods/pixel-journey) | 像素旅途 Pixel Journey | 像素风景与 3D 踩字歌词；15 项上游参数 + 透明背景；宿主字体 / `wordColors` |
| [`mods/signal-channel`](mods/signal-channel) | 失真频道 Signal | Three.js CRT 电视塔舞台；41 项上游参数 + 透明背景；宿主字体 / `wordColors`；资源自包含 |
| [`mods/huayu`](mods/huayu) | 话语 Huayu | 聊天记录气泡歌词；56 项上游参数 + 透明背景；宿主字体 / `wordColors` |
| [`mods/moonfall`](mods/moonfall) | 月落星阶 Moonfall（v1.4.0 新） | 螺旋金阶、月相、星海、极光与弧形歌词；68 项上游参数 + 透明背景；宿主字体 / `wordColors` |
| [`mods/sandglint`](mods/sandglint) | 流麻闪粉 Sandglint（v1.4.0 新） | WebGL2 流体颜料、闪粉微片、3D 跟随运镜；60 项上游参数 + 透明背景；宿主字体 / `wordColors` |

## 特性

- **全部参数**：250 项上游参数 + 6 个透明背景开关，全部进入 Folia 设置 schema 与自定义面板，兼容 `settings.set(patch)` 和 `settings.set(key, value)`。
- **透明背景**：开关常驻设置面板最顶部的高亮卡片，不藏在标签页里；打开后 Folia 自己的背景直接透出，并提供浅色/明亮背景下的可读性处理。
- **宿主字体**：只用 `folium.theme.resolveFontStack(theme)`；不内置字体文件，不注册 `@font-face` / `FontFace`。
- **宿主关键词着色**：读取 Folia 主题 `wordColors`，按 Folia 的同规则匹配并给主歌词的字形/星尘/像素字模/气泡上色；主题变化即时生效。
- **i18n**：`zh-CN` / `zh-TW` / `en` / `in` / `vi`。

各模组的完整说明、参数表、安装、验证与已知限制见其 `README.md`。

## 许可

整体按 GNU AGPL-3.0-only 发布；每个模组目录带上游 Zilux2 的 AGPL 全文。摘星与失真频道内嵌 Three.js（MIT），另附 `vendor/LICENSE-THREE.txt` 与 `vendor/NOTICE.md`。对应源码与重建说明在各模组的 `vendor/build/`。

上游：https://github.com/KaFuuChino2006/Zilux2 （v1.4.0，commit `68af644`；前四个旧模组基于 v1.3.18）。
