# 梅雨百货 · 上海千禧梦核探索游戏

![梅雨百货中庭、指挥蛙和远处的粉黄双塔](./preview.jpg)

上海，2001 年 7 月 16 日，下午四点四十分。商场已经歇业，许愿池里的青蛙仍然举着指挥棒。

这是一款第一人称 3D 探索游戏。你可以沿停运的扶梯走遍四层，从天桥俯瞰露天中庭，也可以打开手电筒，循着风铃声寻找二楼的汤屋。没有时间限制。找到三处试音点，就能让许愿池的音乐喷泉再次开演。

## 开始游戏

用电脑上的新版 Chrome 或 Edge 打开发布后的网址，点击 **进入商场**。建议开启硬件加速并戴上耳机。游戏需要键盘和鼠标，暂未适配手机触屏。

离线游玩只需下载并双击 `index.html`。游戏模型、材质、音效和 Three.js 已内嵌，无需安装依赖。浏览器允许时会自动保存位置、手电筒状态和试音进度。每位玩家的存档保存在自己的浏览器中。

| 操作 | 按键 |
| --- | --- |
| 行走、快走 | WASD、按住 Shift |
| 环视 | 鼠标或方向键，鼠标未锁定时可按住拖动 |
| 开关手电筒 | F |
| 靠近并面向物件互动 | E |
| 楼层导览和试音进度 | M |
| 保存照片、隐藏界面 | C、H |
| 暂停、静音设置、回到中庭 | Esc 或 P 打开菜单 |

## 发布到 GitHub Pages

1. [新建仓库](https://github.com/new)，建议命名为 `MeiyuMall`。使用个人免费账户时请选择 **Public**。发布后，任何人都能访问游戏和公开仓库中的文件。
2. 解压发布包，将 **index.html、preview.jpg、README.md** 三个文件一起上传到仓库根目录，提交到 `main` 分支。打开仓库首页应能直接看到三个文件。请勿直接上传 ZIP 或套一层文件夹。
3. 打开仓库的 **Settings → Pages**，在 **Build and deployment** 中将 **Source** 设为 **Deploy from a branch**。
4. 选择 **main** 和 **/ (root)**，点击 **Save**。如果文件提交到了其他分支，请选择实际分支。
5. 部署完成后点击 **Visit site**，把打开的游戏网址发给好友。若使用上面的仓库名，网址通常形如 `https://你的用户名.github.io/MeiyuMall/`。

更新游戏时，在同一仓库和分支替换根目录的 `index.html` 并提交即可。原来的分享网址可以继续使用。

参见 [GitHub Pages 官方发布说明](https://docs.github.com/zh/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 关于作品

商场根据废旧商业空间的参考照片创作，店名、布局和故事为虚构。场景使用 Three.js 实时渲染，声音由 Web Audio 合成。Three.js 的 MIT 许可已保留在网页源代码内。
