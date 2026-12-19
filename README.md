# 覃塘高中 · 自由漫游 · 豆包追逐

> 用浏览器重走一遍记忆里的高中校园。
> 基于 **Three.js** 的单文件离线 3D 第一人称场景：三时段校园漫游、僵尸挑战、以及「豆包追逐」恐怖模式（手持野荷 AK-47，在雾夜校园里被 3 倍体型的 Q 版豆包追）。

<p align="center">
  <img src="screenshots/05-doubao-full.jpg" width="86%" alt="雾夜校园里的 3 倍豆包">
</p>

<p align="center">
  <img src="screenshots/01-rifle-gate.jpg" width="32%" alt="校门 · 野荷 AK-47">
  <img src="screenshots/06-doubao-shorts.jpg" width="32%" alt="豆包 · 短裤与白袜">
  <img src="screenshots/04-red-gallery.jpg" width="32%" alt="红瓦长廊 · 夕阳">
</p>

## 立即游玩

1. 到 **[Releases](https://github.com/lzp456789/qintang-campus/releases/latest)** 下载 Release 中的 `qintang-campus-1.0.0.html`（第一版，约 105 MB）或 `qintang-campus-2.0.0.html`（第二版，约 108 MB），按需重命名为 `覃塘高中·自由漫游.html`；也可从仓库直接下载同名 HTML（Git LFS，当前为第二版）。
2. 在电脑上用 **Chrome / Edge** 打开（首次加载约 5–20 秒，等它读完 100 MB）。
3. 开始页选 **豆包追逐 / 僵尸挑战 / 自由漫游**。

> 不要在微信、QQ 内置浏览器里直接点开；手机端建议 Chrome + 横屏，卡的话把画质调成「流畅」。

## 内容

- **校园漫游**：按实拍视频近似还原的覃塘高中校园——校门、教学楼、红瓦长廊、蓝色跑道操场、食堂、宿舍、古榕、福寿寺、敬师亭等 19 个定位点；WASD + 鼠标第一人称，支持跳跃、地图传送、三时段（白日 / 夕阳 / 夜晚）、三档画质与 21 套 PBR 材质。
- **僵尸挑战**：三波 15 只僵尸，可开枪、换弹、检视、触屏操作，通关有结算。
- **豆包追逐**：雾夜模式的追逐恐怖玩法。
  - 豆包：棕褐侧分短发、红围巾、黑短袖、**深灰短裤露腿**、白袜黑鞋，3 倍体型（约 4.7 米），永远闭口微笑。
  - 被盯住时会停步歪头，移开视线才会靠近/瞬移；越近心跳越快、暗角越重、镜头越抖。
  - 按 **T** 或触屏「回头」可瞬间转身 180°；被追上会出现贴脸 Jumpscare 和「被豆包找到了」。
  - 开枪可打退它；累计命中 3 次进入第二形态（黑眼、长围巾、更快）。
- **武器**：CS2 选手 donk 常用的 **AK-47 | 野荷** 皮肤（纯程序化绘制的低模 + 手绘贴图），30 发弹匣、连射后坐力、换弹、I 键横枪检视；另可切 12 发手枪。
- **单文件离线**：Three.js、几何、贴图、JS 全部 base64 打包进一个 HTML；不联网、无外部资源、无追踪。

| 开始页 | 豆包 · 短裤全身 | 被追上 · 贴脸 |
|---|---|---|
| ![](screenshots/09-doubao-menu.jpg) | ![](screenshots/06-doubao-shorts.jpg) | ![](screenshots/08-doubao-face.jpg) |

## 操作

| 按键 | 作用 |
|---|---|
| W / A / S / D | 移动（Shift 加速、空格跳跃） |
| 鼠标 / 方向键 | 转向（减号、加号调灵敏度） |
| 左键 / **X** | 开火（按住连射） |
| **R** | 换弹（步枪 2.5 秒，打空自动换弹） |
| **E** | 在 AK-47 与手枪之间切换 |
| **I** | 横枪检视（再按收起） |
| **T** | 豆包追逐中：回头 180° |
| **J** | 切换「豆包追逐 / 普通僵尸挑战」 |
| **V** | 在挑战与自由漫游之间切换 |
| 1 / 2 / 3 | 白日 / 夕阳 / 夜晚 |
| **Q** | 切换画质（卡顿选「流畅」） |
| **M** | 校园地图（可点地点传送，看地图时暂停） |
| **B** / **P** | 开关音效 / 暂停 |
| F / H / Esc | 全屏 / 隐藏界面与武器 / 释放鼠标 |

触屏：左侧摇杆移动、右侧滑动转向；有 跳跃、检视、换枪、开火、换弹、回头 按钮。

## 构建（开发者）

源码位于 `work/three/pbr/`，模块化 JS 由脚本拼装成单文件：

```bash
# 环境：Python 3.13+，Pillow，Playwright（本机 Python 位于 D:\Python314）
# 如需复用随项目提供的 work/libs，请把 PYTHONPATH 指到 work/libs
python prepare.py        # 拼 app.js：viewer.js + movement / arsenal / lotus / rifle / doubao / survival / gunplay / modes ...
python pack.py           # 打包单文件 walk.html（内联 three.js、几何、贴图，约 105 MB）
# 跑 Chrome/Edge 自动自检（check / battle / dou / arsenal / rifle_photos / movement）
python release.py "outputs"   # 校验 qa/ 与 walk.html 一致后发布 html、截图与使用说明
```

> `release.py` 会核对 `qa/` 里各浏览器测试的 sha256 与 `walk.html` 一致，所以改动源码后必须重跑对应 QA 再发布。

### 目录

```
work/three/pbr/
  prepare.py / pack.py / release.py   构建三件套
  viewer.js materials.js light.js     场景、材质、光照
  movement.js arsenal.js rifle.js lotus.js doubao.js survival.js gunplay.js modes.js ...
  dou-model.js                        豆包模型（程序化低模）
  viewer.html viewer.css scene.json   页面骨架与场景数据
  geometry.bin.gz bakeuv.gz tex/      校园几何、烘焙 UV、贴图
  qa/                                 自动测试输出的截图与 JSON（构建产物，不入库）
```

## 已知限制

- **体积**：单文件约 100 MB（105,045,622 字节），首次加载慢；手机端发热/掉帧属正常，建议桌面 Chrome/Edge。
- **还原度**：校园按个人提供的视频与照片近似还原，没有全校测绘尺寸，**不保证严格 1:1**；教室、寝室等封闭室内未建模，部分标语/植被/灯光为近似或程序生成。
- **浏览器**：Windows 上 Chrome / Edge 实测通过；其他浏览器未系统测试。

## 声明

- 这是**非官方的个人爱好作品**，仅供学习交流，**请勿商用**。
- 「豆包」角色形象版权归字节跳动所有；CS2「AK-47 | 野荷」皮肤与相关商标归 Valve 所有；游戏仅以程序化几何和手绘贴图进行同人致敬，未使用官方模型或贴图资产。
- 场景为根据公开可见的校园环境制作的同人还原；如相关权利人（含学校）提出异议，会立即删除相关内容。
- 部分表面与天空素材改编自 [Poly Haven](https://polyhaven.com/) 的 CC0 资源；渲染基于 [Three.js](https://threejs.org/)（MIT）。

## License

代码以 MIT 许可开源（见 `LICENSE`）；角色形象、皮肤设计与校园相关素材不适用 MIT，仅随项目作同人展示。
