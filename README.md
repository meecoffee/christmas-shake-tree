# 圣诞摇摇树（Christmas Shake Tree）

零依赖纯前端圣诞互动页面（同时兼容直接上传 **GitHub Pages** 在线访问分享）。

## 功能亮点
- **摇晃圣诞树收礼物**：支持手机摇一摇（`devicemotion`）、点击圣诞树或按钮，带阻尼弹簧摇晃物理与 3 连击「礼物雨」彩蛋。
- **圣诞老人 × AI 荧光精灵**：底部对话框输入任意内容，发光的 AI 四角星精灵会沿圣诞树从下到上做 3D 前后环绕飞行，到达树顶时绽放星光光环并弹出梦幻回信卡片。
- **内置八音盒版《We Wish You a Merry Christmas》**：纯 Web Audio API 实时合成，无需外部音频文件。
- **零服务器藏礼分享**：写好礼盒名称、祝福语与署名后一键复制 `?gift=...` 专属链接，好友打开后礼物自动挂上Ta的圣诞树。
- **我的圣诞袜收藏袋**：自动使用 `localStorage` 本地记录摇到的 12 款预设祝福、好友专属礼盒与 AI 回信。

## 上传到 GitHub 并生成可分享链接（3 步）
1. 在 GitHub 新建一个公开仓库（Public），例如 `christmas-shake-tree`。
2. 点击 **Add file → Upload files**，把 `index.html` 和本 `README.md` 拖进去，点 **Commit changes**。
3. 进入仓库 **Settings → Pages**，`Branch` 选择 `main` / `/ (root)` 点 **Save**，等约 1 分钟即可拿到在线网址：`https://<你的用户名>.github.io/christmas-shake-tree/`，直接发给朋友手机打开就能玩。
