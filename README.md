# harrysuta.github.io

GitHub Pages 个人主页：移动流量 / 话费活动聚合页，汇总各类免费领取活动，点击条目跳转至对应活动页。

在线访问：**https://harrysuta.github.io**

## 怎么维护

纯静态，无构建步骤：

- `index.html` — 页面本体（样式内联）
- `data.json` — 活动数据，页面加载时拉取渲染

新增活动：向 `data.json` 的 `activities` 数组添加条目：

```json
{
  "id": 14,
  "title": "活动名",
  "type": "流量",
  "amount": "2GB",
  "validity": "7天",
  "content": "领取说明",
  "link": "https://...",
  "note": "备注（官方链接/短链接/地区限制）"
}
```

推送后 Pages 自动重新部署，无需其他操作。
