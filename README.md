# 一拍之差 · Half a Beat

**[下载完整壁纸包 · ZIP](https://github.com/QIUYBAF/half-a-beat-wallpaper/releases/download/v4/Half_A_Beat_WE_V4.zip)**　·　[发布页与 SHA-256](https://github.com/QIUYBAF/half-a-beat-wallpaper/releases/tag/v4)

**Windows / 3840 × 2160 / 60 fps / 24 秒循环**　·　Steam 创意工坊版已提交审核，当前请用上方安装包。

在 Releases 的 **Assets** 下选 **`Half_A_Beat_WE_V4.zip`**（约 98 MB）。两个 `Source code` 压缩包只含说明和预览。需自备 [Wallpaper Engine](https://store.steampowered.com/app/431960/Wallpaper_Engine/)。

![尾鸟回头，绿色的头发和金色纸片被风吹起，梅还没来得及站稳](preview/V4.jpg)

尾鸟拉起梅的手，金纸翻了个面。把这一秒留在桌面上，风就不会停了。

## 装到桌面

1. 从 Steam 启动 Wallpaper Engine，记下原壁纸或保存当前播放列表。
2. 把 **整个 ZIP** 解压到准备长期保留的位置，双击解压后的 `Start.cmd`。它只负责把项目路径交给本机已安装的 Wallpaper Engine。
3. 若 Steam 与壁纸引擎分装在不同的盘，在 Steam 中打开 Wallpaper Engine 的本地文件，把 `wallpaper64.exe` 或 `wallpaper32.exe` 拖到 `Start.cmd` 上。

**手动导入**　把整个 `Half_A_Beat` 文件夹复制到 Wallpaper Engine 安装目录的 `projects\myprojects\` 下。若已有同名项目，请给新文件夹改名。用壁纸编辑器打开 `Half_A_Beat/project.json`。单独打开 `scene.webm` 只能看到循环画面。

## 时钟与 32 段像素频谱

壁纸本身无声。打开电脑上的声音，光柱会随本机输出跳动，安静时回到基线。桌面频谱需要 Wallpaper Engine 的音频输入接口，普通浏览器无法显示实时响应。

在壁纸属性里可分别关闭「本地时钟」「像素频谱」和「金色峰值标记」。想把时钟移到底部，可将水平、垂直中心设为 **50%、81%**，打开「夜光配色」，试试 **124%** 灵敏度和 **114%** 组件大小。双击桌面空白处也能试调，长期保留请用壁纸属性。

<details>
<summary>校验原始安装包</summary>

在下载目录打开 PowerShell，运行 `Get-FileHash .\Half_A_Beat_WE_V4.zip -Algorithm SHA256`。文件大小为 97,804,350 字节，校验值如下。

```text
161dfed7b3f0e3fd3812f131e34801e7423a40ec5622a98050092a4956a36a82
```
</details>

---

橙酱主创 × Grace（AI）协作编程　·　薇纷芳橙

参考《生徒会にも穴はある！》片尾的非官方二次创作。原画面 © むちまろ／講談社・アニプレックス。原作和角色权利归各自权利人，本仓库未对第三方素材授予开源许可。
