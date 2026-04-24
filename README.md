# Reviews Swiper Carousel

一个基于 **Bootstrap v5** 和 **Swiper 11** 制作的响应式评论轮播模块，适合用于官网首页、落地页、产品页或客户评价展示区。

![Reviews Swiper Screenshot](images/reviews-01.png)

## 功能特点

- 基于 Bootstrap v5 页面宽度体系开发
- 自定义最大宽度 `1800px`
- 使用 Swiper 实现评论卡片轮播
- 桌面端一屏显示 4 列评论
- 点击右箭头每次向后滑动 3 列
- 初始状态左箭头禁用，不会向前滑动
- 手机端一屏显示 1 列，避免右侧卡片露出
- 支持响应式布局
- 支持卡片 hover 倾斜和轻微上浮效果
- 轮播区域超出部分隐藏
- 本地引入 Bootstrap 和 Swiper，无需 CDN

## 预览截图

请将截图文件放到：

```text
images/reviews-01.png
```

README 中已经使用下面的方式引用截图：

```md
![Reviews Swiper Screenshot](images/reviews-01.png)
```

## 项目结构

```text
reviews-swiper/
├── css/
│   ├── bootstrap.min.css
│   ├── style.css
│   └── swiper-bundle.min.css
├── images/
│   ├── avatar-01.jpg
│   ├── avatar-02.jpg
│   └── reviews-01.png
├── js/
│   └── swiper-bundle.min.js
├── index.html
└── README.md
```

## 使用方法

直接打开 `index.html` 即可查看效果。

也可以将以下文件复制到你的项目中：

```html
<link href="css/bootstrap.min.css" rel="stylesheet" />
<link rel="stylesheet" href="css/swiper-bundle.min.css" />
<link rel="stylesheet" href="css/style.css" />
```

页面底部引入 Swiper JS：

```html
<script src="js/swiper-bundle.min.js"></script>
```

然后复制 `index.html` 中的评论模块结构：

```html
<section class="testimonial-section">
  ...
</section>
```

## Swiper 配置

当前轮播配置如下：

```js
const testimonialSwiper = new Swiper('.testimonial-swiper', {
  slidesPerView: 1,
  slidesPerGroup: 1,
  spaceBetween: 16,
  speed: 650,
  loop: false,
  rewind: false,
  initialSlide: 0,
  watchOverflow: true,
  autoplay: false,
  navigation: {
    nextEl: '.swiper-button-next',
    prevEl: '.swiper-button-prev'
  },
  breakpoints: {
    576: {
      slidesPerView: 2,
      slidesPerGroup: 2,
      spaceBetween: 18
    },
    992: {
      slidesPerView: 3,
      slidesPerGroup: 3,
      spaceBetween: 18
    },
    1200: {
      slidesPerView: 4,
      slidesPerGroup: 3,
      spaceBetween: 18
    }
  }
});
```

## 开启自动播放

默认关闭自动播放：

```js
autoplay: false,
```

如需开启自动播放，可以改成：

```js
autoplay: {
  delay: 2800,
  disableOnInteraction: false,
  pauseOnMouseEnter: true
},
```

这样会自动轮播，并且鼠标悬停时暂停。

## 修改最大宽度

最大宽度在 `css/style.css` 中设置：

```css
.container-1800 {
  width: 100%;
  max-width: 1800px;
  margin-right: auto;
  margin-left: auto;
  padding-right: var(--bs-gutter-x, .75rem);
  padding-left: var(--bs-gutter-x, .75rem);
}
```

需要改成其他宽度时，修改 `max-width` 即可。

## 修改评论内容

每一条评论使用 `article.tweet-card` 结构：

```html
<article class="tweet-card">
  <div class="tweet-user">
    <img class="tweet-avatar" src="images/avatar-01.jpg" alt="Kevin Chee" />
    <div>
      <div class="tweet-name-row">
        <div class="tweet-name">Kevin Chee</div>
      </div>
      <div class="tweet-handle">@Kev_Chee</div>
    </div>
  </div>
  <p class="tweet-text">这里填写评论内容。</p>
</article>
```

你可以直接修改：

- 头像路径：`src="images/avatar-01.jpg"`
- 用户名：`.tweet-name`
- 用户账号：`.tweet-handle`
- 评论内容：`.tweet-text`

## 响应式规则

| 屏幕宽度 | 显示列数 | 每次滑动 |
| --- | ---: | ---: |
| 默认 / 手机端 | 1 | 1 |
| ≥ 576px | 2 | 2 |
| ≥ 992px | 3 | 3 |
| ≥ 1200px | 4 | 3 |

## 依赖

- Bootstrap v5.3.3
- Swiper 11.2.10

项目中已经包含所需的 CSS 和 JS 文件，可以本地运行。

## 许可

可自由用于个人或商业项目。
