<div align="center"><a name="readme-top"></a>

<img src="https://raw.githubusercontent.com/lost999tt/test.py/master/data/meow.gif" width="380" alt="趴在 Python 终端上摇尾巴的小橘猫，屏幕上写着 print('meow')" />

# [MyLabelme · 视频逐帧标注][repo]

给夜间道路视频里的行人和骑行者画框，少做几次重复操作

**[标注流程](#workflow)**　·　[安装运行](#run)　·　[快捷键](#keys)　·　[文件保存](#files)　·　[问题反馈][issues]

[![Stars][stars-badge]][stars]
[![Forks][forks-badge]][forks]
[![Issues][issues-badge]][issues]
[![Last commit][commit-badge]][commits]

[![Python][python-badge]](./pyproject.toml)
[![PyQt5](https://img.shields.io/badge/PyQt5-419044?style=flat-square&logo=qt&logoColor=white)](./requirements-win64.txt)
[![Labelme](https://img.shields.io/badge/Labelme-6.3.1-5187ce?style=flat-square)](https://github.com/wkentaro/labelme/tree/v6.3.1)
[![GPL](https://img.shields.io/badge/License-GPLv3-866ac2?style=flat-square)](./LICENSE)

基于 Labelme 6.3.1 的非官方修改版　·　[版本与许可](#license)

</div>

<a name="workflow"></a>

## 🌙 标注流程

给夜间道路视频做标注时，同一个人常常会出现在连续几十帧里。我改了这版 Labelme，让已经画好的框可以接着用，漏掉的几帧也能补回来。

**🔍 看清画面**　打开抽帧后的图片目录，调整亮度和对比度。切图时可以保留缩放和视野，重启后仍能沿用亮度设置。放大后还可以打开像素显示，检查目标边缘。

**📐 画框与微调**　拖动矩形边角调整大小，用方向键微调位置。在空白处拖动可以框选多个目标。

**🚶 跟随目标**　按标签和 ID 区分目标。中间几帧没有框时，继续翻到有匹配目标的帧，程序会重新选中它。

| 遇到的情况 | 可以用 | 处理方式 |
| --- | --- | --- |
| 后面几帧还没画 | 复制到后续帧 | 跳过已有同标签、同 ID 目标的帧 |
| 当前框改了，后面的框也要跟着调 | 同步修改 | 下一帧沿用当前框的位置和大小，之后按递减或插值调整 |
| 同步范围里偶尔漏了一帧 | 自动补齐 | 沿用同步帧数，补上缺失的匹配框 |
| 起点和终点都画好了 | 轨迹预测 | 在所选范围内，按已有框分段插值补齐中间帧 |

> 例如，第 10 帧和第 14 帧都标了同一个骑行者，中间三帧漏标了。选中这段范围做轨迹预测，再逐帧检查第 11～13 帧。遇到急转弯或遮挡时，记得手动修正。

<details>
<summary>🏷️ 批量整理标签、ID 和界面设置</summary>

- 按当前目录汇总标签和 ID，支持批量改名、合并、清除 ID 和删除匹配标注。
- 支持检测重复目标、按标签和 ID 配色、显示框名。点击眼睛图标切换显隐，切帧后保留状态。
- 可搜索和统计文件，切换文件名与完整路径显示。即时删除等界面开关会保留上次设置。

</details>

<a name="run"></a>

## 💻 安装运行

当前版本以源码发布。在 Windows x64 上准备好 Git 和 Conda，打开 Anaconda Prompt，依次执行以下命令。

```shell
git clone https://github.com/lost999tt/mylabelme.git
cd mylabelme
conda env create -f environment-win64.yml
conda activate mylabelme
python -m pip install --no-deps .
python -m labelme
```

之后只需激活 `mylabelme` 环境，再运行 `python -m labelme`。窗口显示 MyLabelme，Python 包名仍为 `labelme`。

[环境配置](./environment-win64.yml)　·　[依赖版本](./requirements-win64.txt)　·　[快捷键与预设标签示例](./mylabelmerc.example.yaml)

<details>
<summary>📦 旧版 Windows 环境与文件校验</summary>

[2026-11-26 Windows 备份](https://github.com/lost999tt/mylabelme/releases/tag/mylabelme-2026.11.26) 对应[旧版源码](https://github.com/lost999tt/mylabelme/tree/5775c2b56918bd5bcc746779609a02f48ccfd64c)，仍显示 Labelme。新版请按下节从源码安装。

[源码校验清单](./labelme-source-sha256.json) 记录源码及资源文件的 SHA-256。[修改补丁](./patches/labelme-6.3.1.patch) 用于核对相对上游的变更。历史发布页的 `SHA256SUMS.txt` 用于校验环境压缩包。

</details>

<a name="keys"></a>

## ⌨️ 快捷键

| 操作 | 按键 |
| --- | --- |
| 新建矩形 | <kbd>Ctrl</kbd>+<kbd>D</kbd> |
| 编辑模式 | <kbd>Esc</kbd> |
| 复制形状 | <kbd>Ctrl</kbd>+<kbd>R</kbd> |
| 缩放 | 鼠标滚轮 |
| 平移画布 | 按住鼠标中键拖动 |
| 微调方框 | <kbd>方向键</kbd> |
| 加大微调步长 | <kbd>Shift</kbd>+<kbd>方向键</kbd> |
| 删除选中形状 | <kbd>Delete</kbd>，是否确认由立即删除开关控制 |

<a name="files"></a>

## 📂 文件保存

默认在图片目录下新建一个带 `_json` 后缀的同名目录。指定输出目录时优先使用指定位置，旧标注仍可从原位置读取。

```text
project/
├── 001.jpg
├── 002.jpg
└── project_json/
    ├── 001.json
    └── 002.json
```

沿用 Labelme 的 JSON 字段。`imagePath` 相对于 JSON 所在目录，矩形用原图上两个对角点的浮点坐标表示。配色、显隐和像素显示等选项保存在程序配置中。

<a name="license"></a>

## 📄 版本与许可

**非官方修改版**，由 lost999tt 基于 Kentaro Wada 及贡献者的 [Labelme 6.3.1](https://github.com/wkentaro/labelme/tree/v6.3.1) 修改，用于视频抽帧后的行人和非机动车标注。原作版权归原作者及相应权利人所有。项目与上游无官方隶属关系。

- 2026-11-26 公开定制版，修改了框选编辑、跨帧同步、插值和显示操作，详见下方功能列表。
- 2026-12-16 更新应用名称、关于窗口、版本标识和许可资料。Python 包名仍为 labelme。

本项目依据 [GPL-3.0-only](LICENSE) 发布，在适用法律允许的范围内不提供担保。见[第三方许可和源码索引](THIRD_PARTY.md)。

<div align="right">

[![返回顶部][top-badge]](#readme-top)

</div>

[repo]: https://github.com/lost999tt/mylabelme
[stars]: https://github.com/lost999tt/mylabelme/stargazers
[forks]: https://github.com/lost999tt/mylabelme/forks
[issues]: https://github.com/lost999tt/mylabelme/issues
[commits]: https://github.com/lost999tt/mylabelme/commits/main/
[stars-badge]: https://img.shields.io/github/stars/lost999tt/mylabelme?style=flat-square&logo=github&label=Stars&color=e9ab36
[forks-badge]: https://img.shields.io/github/forks/lost999tt/mylabelme?style=flat-square&logo=github&label=Forks&color=5187ce
[issues-badge]: https://img.shields.io/github/issues/lost999tt/mylabelme?style=flat-square&logo=github&label=Issues&color=799960
[commit-badge]: https://img.shields.io/github/last-commit/lost999tt/mylabelme?style=flat-square&logo=github&label=Updated&color=866ac2
[python-badge]: https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white
[top-badge]: https://img.shields.io/badge/%E2%86%91_BACK_TO_TOP-25292E?style=flat-square
