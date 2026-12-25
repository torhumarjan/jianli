# 驾驶员个人简历网页 · 源码说明

单文件静态简历页面（HTML + 内联 CSS / 原生 JS），无构建工具。页面样式、脚本、字体与图片均走本地相对路径；只有背景音乐会在用户第一次点击播放时才请求第三方链接。直接用浏览器打开 `index.html` 即可预览。

## 目录结构

```
jianli/
├── index.html                         # 前台页面入口（内联样式与脚本均在此文件内）
├── README.md                          # 本说明文件
└── assets/
    ├── images/
    │   ├── truck.webp                 # 货车轮播图 + 视频区旁配图
    │   ├── bus.webp                   # 客车轮播图
    │   ├── avatar.webp                # 头像（240×240）
    │   ├── logo.webp                  # 页面 Logo（128×128）+ DPlayer 右上角 Logo
    │   ├── favicon.png                # 浏览器图标（64×64）
    │   ├── cover.svg                  # 音乐播放器默认封面
    │   ├── 123.mp4 / poster.jpg       # DPlayer 视频源与封面（第三方安全教育素材，发布前请确认授权或替换）
    │   ├── logo.png / avatar.png / truck.png / bus.png   # 原始大图，已不再被页面引用
    │   └── avatar.gif                 # 带第三方水印的原音乐封面，已不再引用
    └── vendor/
        ├── DPlayer.min.js / .css      # 本地 DPlayer 1.25 播放器资源（当前已加载）
        └── fontawesome/
            ├── css/font-awesome.min.css
            └── fonts/                 # FA 4.7 字体：woff2 / woff / ttf
```

## 本次优化

- 视觉风格、布局与配色体系保持不变，主要做了素材压缩、残留引用清理、无障碍和可维护性优化。
- 视频区恢复本地 DPlayer 播放器：视频源为 `assets/images/123.mp4`，封面为 `assets/images/poster.jpg`，右上角显示 `assets/images/logo.webp`；视频不可用时回退到原生 `<video>` 或“视频即将上线”占位。
- “职业亮点”卡片保留，其下恢复原“站点统计”卡片与本地计数脚本（访问次数等为 localStorage 演示值，并非真实全站统计）；“💬 简历人心里话”折叠块及相关样式已移除。
- 图片改用 WebP/按显示尺寸压缩：首屏两张轮播图约 2.7MB → 约 0.23MB，头像 351KB → 8KB，Logo 60KB → 2.3KB；压缩素材已上传并部署到线上 `assets/images/`。页面补充了 `width/height`、`loading="lazy"`、`decoding="async"`。
- 音乐列表去重为 2 首，入口改为 HTTPS，并且用户首次点击播放时才请求音频；默认封面改为自绘 SVG 封面，不再使用带“千图”水印的 GIF。
- 修复自动主题切回“自动”后不再定时检查时段的问题；新增 `<h1>`、轮播指示点改为键盘可操作的按钮、播放进度支持键盘调节，并修正浅色主题的文字对比度。

## 本地预览

1. 直接双击 `index.html`，或用 Chrome / Edge / Safari / Firefox 打开。
2. 页面支持浅色 / 深色 / 自动三种主题，右上角按钮切换；选择通过 localStorage 本地记忆。
3. 响应式布局：桌面双栏并排，手机端自动堆叠。

## 可替换资源与配置位置（均在 `index.html` 内）

### 背景音乐
- 脚本顶部 `TRACKS` 数组：`title`（曲名）、`artist`（歌手 / 专辑）、`src`（音频直链）、`cover`（封面图，留空使用 `assets/images/cover.svg`）。
- 音频首次点击播放时才加载；若音频不可用，卡片会显示占位提示，不影响页面其他内容。背景音乐为第三方外链，正式发布前建议换成本地且已获授权的音频，不需要时可删除音乐卡片。
- 音乐标题、艺人文案可在 HTML 初始文本与 `TRACKS` 中同步修改。

### DPlayer 视频
- 当前启用本地 DPlayer 1.25：视频源 `assets/images/123.mp4`、封面 `assets/images/poster.jpg`、右上角 Logo `assets/images/logo.webp`。
- 配置在 `index.html` 底部“DPlayer 视频播放器”IIFE 内：`VIDEO_SRC`、`VIDEO_POSTER`、`VIDEO_LOGO`、`THEME`。
- 右上角 Logo 通过 DPlayer 的 `logo` 选项实现，CSS 的 `.video-box .dplayer-logo` 将它从默认左上角移到了右上角（16px，44×44，圆角）。
- DPlayer 1.25 的模板存在表单字段问题（弹幕输入框缺少 id/name、三个开关的 `label for` 指向不存在的 id）；初始化后由 `patchDPlayerFields()` 补齐，消除 Chrome DevTools Issues 提示，不影响播放行为。
- 注意：当前 `123.mp4` / `poster.jpg` 是第三方“学校安全教育平台”的交通安全教育内容，并非本人介绍或行车记录；正式发布前请确认授权，或替换成本人真实视频及对应封面。
- DPlayer 脚本未加载或初始化失败时会降级为原生 `<video>`；视频不可用时显示“视频即将上线”占位。

### 图片
- 直接替换 `assets/images/` 下同名文件：`truck.webp`、`bus.webp`、`avatar.webp`、`logo.webp`、`favicon.png`、`cover.svg`。
- 原始 PNG / GIF 只是保留备份，页面已不再加载；正式发布前建议把它们移出发布目录，避免被误访问。

### 图标字体
- Font Awesome 4.7：`assets/vendor/fontawesome/`，均为本地资源。

## 备注

- 页面中姓名 `吐****力`、电话 `133****5518` 为脱敏文本，电子邮箱已做成 `mailto:` 链接；如需访客直接拨号，请补全手机号后把电话改为 `tel:` 链接。
- “职业亮点”里的 20+ 年驾龄、A1·A2、无重大交通责任事故、3 次年度考核优秀均来自原页面文案，正式发布前仍建议本人核对。
