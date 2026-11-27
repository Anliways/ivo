# ivo — IVOIncubator

IVOIncubator 精品手机游戏资源站：发现优质手机游戏 — 僵尸生存、模拟经营、像素冒险。

纯静态站点（原生 HTML / CSS / JavaScript，无构建步骤），带 PWA 支持（`manifest.json` + Service Worker）。

## 页面

```
├── index.html    # 首页（最新上架、玩家社群）
├── charts.html   # 排行榜
├── game.html     # 游戏详情
├── play.html     # 在线试玩
├── favorites.html# 收藏
├── stats.html    # 数据统计
├── data.js       # 游戏数据
├── assets/       # 静态资源
└── sw.js         # Service Worker
```

## 本地预览

直接用任意静态服务器打开根目录即可，例如：

```bash
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## License

[MIT](LICENSE)
