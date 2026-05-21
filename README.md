# Macfonts

这是我的 macOS 字体备份仓库，用来保存个人常用字体文件，方便在换机、重装系统或配置新环境时快速还原。

## 目录结构

```text
Macfonts/
├── README.md
└── fonts/
    ├── MesloLGS NF Regular.ttf
    ├── simhei.ttf
    ├── 仿宋GB2312.ttf
    ├── 方正小标宋简体.ttf
    └── 楷体 GB2312.ttf
```

## 字体清单

| 字体文件 | 格式 | 大小 | 说明 |
| --- | --- | ---: | --- |
| `MesloLGS NF Regular.ttf` | TTF | 2.5 MB | Nerd Font 字体，常用于终端、编辑器和命令行图标显示 |
| `simhei.ttf` | TTF | 9.6 MB | 黑体相关字体 |
| `仿宋GB2312.ttf` | TTF | 3.8 MB | 仿宋 GB2312 字体 |
| `方正小标宋简体.ttf` | TTF | 3.6 MB | 方正小标宋简体 |
| `楷体 GB2312.ttf` | TTF | 3.9 MB | 楷体 GB2312 字体 |

## 在 macOS 上恢复字体

### 方法一：使用字体册安装

1. 打开 `fonts/` 文件夹。
2. 双击需要安装的 `.ttf` 字体文件。
3. 在“字体册”中点击“安装字体”。

### 方法二：复制到用户字体目录

只安装给当前用户使用：

```bash
mkdir -p ~/Library/Fonts
cp fonts/* ~/Library/Fonts/
```

复制完成后，如果应用没有立即识别字体，可以重启相关应用，或重新登录 macOS。

## 校验文件完整性

如果以后担心字体文件在迁移或下载过程中损坏，可以用下面的命令重新生成 SHA-256 校验值：

```bash
shasum -a 256 fonts/*
```

当前备份的校验值：

```text
d97946186e97f8d7c0139e8983abf40a1d2d086924f2c5dbf1c29bd8f2c6e57d  fonts/MesloLGS NF Regular.ttf
0ee6f6723c29dbf427d12d58ffc11d58e9aa89adda0ab6b06468ee765b1eadf8  fonts/simhei.ttf
fef7cf991b458cabd184b73378918d9d15429010e1d6c804f08d394395c3c3b4  fonts/仿宋GB2312.ttf
5b1d10a2543c436df12aa292b05bff59ce6dae1b5351a90892599a7b3fed5904  fonts/方正小标宋简体.ttf
99092cbb0df301625f46509e85854db8685556551742097ab3fbbc2e2ca0778b  fonts/楷体 GB2312.ttf
```

## 版权说明

- 所有字体仅可用于个人学习交流，如未获得版权方授权，请在24小时内删除字体，否则后果自负。
- 任何人不得分发、销售及用作其他商业用途，否则将承担法律后果。
- 字体版权归原版权方所有，侵删。

