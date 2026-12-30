# 宝贝欢乐岛 · 游戏资源库

新的小游戏在这里独立发布。大厅内置的 18 款游戏仍在[大厅仓库](https://github.com/geekforgeai/baobei-huanle-dao)维护。

## 发布新游戏

1. 依照[游戏接入说明](https://github.com/geekforgeai/baobei-huanle-dao/blob/main/EXTENSIONS.md)准备游戏。把自包含页面放在 `public/<游戏 ID>/<版本>/index.html`，封面和配音放在同一目录。
2. 在 `public/catalog.json` 的 `games` 数组添加对应条目，推送到 `main`。腾讯云 Makers 只发布 `public`，通过根目录的 `edgeone.json` 允许[大厅](https://play.zjxlink.cn/)读取。
3. 确认部署成功，在大厅重新打开后检查游戏、语音、返回和存档。若要回退，保留旧文件，把清单里的版本改回去。

所有发布内容均可公开读取。请勿提交密钥、临时链接、存档或孩子的个人信息。
