# 光敏传感器 · Niko 六档

拖动滑块切换六个档位：**微光 → 烛光 → 霓光 → 圣光 → 神光 → 🥞!?光光?!🥞**

- `index.html` —— 完整单文件，6 张图已内联为 base64，零外部依赖，下载即用
- 直接打开：<https://niko-s-blue-scarf.github.io/photosensitive-sensor/>
- URL 加 `#0` ~ `#5` 可直达某一档

## 操作

- 拖动滑块 / `←` `→` 逐档切换，松手自动吸附到最近档位
- 点击下方档位名直达
- 背景大字随拖动缩放：向右拖变大、向左拖变小，跨档时换字并回正

## 源码

`index.html` 顶部的 `<script>` 里四个数组就是全部配置：`FILES` / `NAMES` / `META` / `COLORS`。

## 致谢

原作 OneShot —— Nightmargin / Eliza Velasquez / GIR。交互形式参考 [liang.itsuyo.top](https://liang.itsuyo.top/)。