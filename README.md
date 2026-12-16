# 四川麻将 · 血战到底（PWA）

单机离线的四川麻将（血战到底），开局可约定换三张、定缺、杠加番、底分、封顶、查大叫、查花猪等线下口头规矩；初始 100 元，无上下限，可输成负数。

## 在线地址

启用 GitHub Pages 后：`https://user-huaixu.github.io/xuezhan-mahjong/`

手机浏览器打开后「添加到主屏幕 / 安装应用」即可全屏离线游玩。

## 本地预览

任何静态服务器均可，例如：`npx serve .` 或 `python -m http.server`。

> Service Worker 只在 `https://` 或 `localhost` 下注册，`file://` 直接打开时游戏能玩但没有离线缓存与安装入口。

## 目录

| 文件 | 说明 |
|---|---|
| `index.html` | 游戏本体（单文件，规则引擎 + 界面） |
| `manifest.webmanifest` | PWA 清单 |
| `sw.js` | Service Worker，负责离线缓存 |
| `icons/` | 应用图标（SVG，含 maskable） |
| `.github/workflows/pages.yml` | 自动部署到 GitHub Pages |
