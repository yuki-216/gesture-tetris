# 俄罗斯方块 · 手势版

<img src="preview.png" alt="游戏界面预览" width="320">

**在线试玩：[https://yuki-216.github.io/gesture-tetris/](https://yuki-216.github.io/gesture-tetris/)**（GitHub Pages 静态部署，手机竖屏全屏最佳）

一款为**手机竖屏**设计的网页俄罗斯方块：没有摇杆、没有操作按钮，全部靠手指在棋盘上拖动、点按、滑动完成。单个 `index.html` 文件、无任何外部依赖，直接放到 GitHub Pages 即可上线。

## 操作方式（全手势）

| 手势 | 效果 |
| --- | --- |
| 左右拖动 | 方块跟着手指相对移动（划多少格走多少格） |
| 点按任意位置 | 顺时针旋转 |
| 长按（停留约 0.22 秒不动） | 按住期间加速下落，松手停止 |

右上角只有三个小图标：声音、暂停、重开。切到后台会自动暂停，最高分保存在浏览器本地。

电脑上也可用键盘：← → 移动，↓ 按住加速下落，↑ / X 旋转，P 暂停，M 效果音开关，B 背景乐开关。

## 玩法与实现要点

- 标准 SRS 旋转 + 踢墙（贴墙旋转有辅助）、7-bag 随机发牌、落地延迟（移动/旋转可续时）
- 计分只来自消行：单/双/三/四行 100/300/500/800 × 等级，连续消行连击奖励，Tetris 背靠背 1.5 倍；纯放方块（包括长按加速下落）不加分
- 每消 10 行升一级，速度按官方重力曲线提升
- Canvas 绘制，DPR 自适应；WebAudio 合成音效与背景循环乐（移动/旋转/踢墙/新块落定/消行连击升调/升级/开始/暂停/新纪录/危险警告/结束；背景乐速度随堆叠高度在 72–102 BPM 间缓慢平滑变速，堆越高略快；无音频文件；效果音与背景乐可分别用右上角两个开关静音）
- 视口锁定、安全区适配、防滚动/防缩放，iOS 可「添加主屏幕」全屏游玩

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库，把本目录的 `index.html`（以及本 README、`preview.png`、`.nojekyll`）推到仓库**根目录**。注意文件名必须是小写 `index.html`。
2. 打开仓库 **Settings → Pages**。
3. 在「Build and deployment」里：Source 选 **Deploy from a branch**，Branch 选 `main`，文件夹选 **`/ (root)`**，点 Save。
4. 等约 1 分钟即可访问：[https://yuki-216.github.io/gesture-tetris/](https://yuki-216.github.io/gesture-tetris/)（仓库主页 About 区也挂着这个地址），用手机打开即可；在菜单里选「添加主屏幕」像 App 一样全屏玩。

本地预览：直接双击 `index.html` 用浏览器打开，或在目录下运行 `python -m http.server 8000` 后访问 `http://localhost:8000`。

## 文件说明

- `index.html` — 游戏本体（样式、脚本、图标全部内嵌，零外部请求）
- `README.md` — 本说明
- `preview.png` — 界面截图
- `.nojekyll` — 让 GitHub Pages 跳过 Jekyll 处理（保持文件原样发布）
