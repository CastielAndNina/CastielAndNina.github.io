# 💍 wedding-inv

Castiel & Nina 婚礼请柬网站 · Wedding Invitation Website

## 文件结构 / File Structure

```
wedding-inv/
├── index.html      ← 主页面
├── style.css       ← 所有样式
├── images/         ← 放照片的文件夹（需手动创建）
│   ├── photo1.jpg
│   └── ...
└── README.md
```

## 如何添加照片 / Adding Photos

1. 把照片文件放入 `images/` 文件夹
2. 打开 `index.html`，找到 `PHOTOS` 数组（搜索 `const PHOTOS`）
3. 按格式添加文件名：

```js
const PHOTOS = [
  { file: "photo1.jpg",  captionZh: "相遇",  captionEn: "The day we met" },
  { file: "photo2.jpg",  captionZh: "求婚",  captionEn: "The proposal" },
];
```

## 部署 / Deployment

GitHub Pages: `https://castrelandnina.github.io/wedding-inv/`
