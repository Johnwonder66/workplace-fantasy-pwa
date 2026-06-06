# 工位爽文局 PWA 测试包

## 项目定位

一个面向打工人的荒诞爽文生成器 / 工位精神回血工具。

核心体验：

```text
工位身份
+ 今日精神状态
+ 职场痛点事件
+ 离谱触发事件
+ 身份/能力突变
+ 职场反差
+ 爽文反杀
+ 嘴替判词
+ 现实拉回提醒
```

## 当前功能

| 模块 | 状态 |
| --- | --- |
| 小窗口竖屏 UI | 已完成 |
| PWA manifest | 已完成 |
| Service Worker 离线缓存 | 已完成 |
| 12 项属性系统 | 已完成 |
| 开局身份选择 | 已完成 |
| 今日精神状态选择 | 已完成 |
| 随机职场事件卡 | 已完成 |
| SSR / UR / SR / R / N 身份线 | 已完成 |
| 结局图鉴本地保存 | 已完成 |
| 结果 Markdown 输出 | 已完成 |

## 本地测试

在当前目录启动静态服务：

```bash
python3 -m http.server 4173
```

浏览器访问：

```text
http://127.0.0.1:4173/index.html
```

## PWA 测试

1. 使用 Chrome / Edge 打开本地服务地址。
2. 地址栏或页面右上角出现安装入口时，点击安装。
3. 安装后关闭网络，重新打开应用。
4. 首页、图鉴、已缓存资源应可离线访问。

## 文件说明

```text
.
├── index.html              # 单页应用，包含 UI、规则、事件库、生成器
├── manifest.webmanifest    # PWA manifest
├── sw.js                   # 离线缓存 Service Worker
├── assets/
│   └── icon.svg            # PWA 图标
└── README.md               # 测试说明
```

## 后续扩展位置

当前为了方便试玩，事件库和规则库都在 `index.html` 内。

建议后续拆分为：

```text
content/
├── attributes.json
├── events.json
├── story-lines.json
├── reminders.json
└── templates.json
```

## 新增事件格式

```js
{
  id: "boss_message_002",
  stage: "下班前消息",
  icon: "💬",
  speaker: "老板",
  text: "18:59，老板说这个事不急，但今晚最好有个初版。",
  require: { worker: 50 },
  choices: [
    {
      text: "回复：收到，明早给你一个更清醒的版本",
      hint: "边界感路线",
      effects: { rebel: 8, emotion: 6, worker: -3 },
      tags: ["边界感"]
    }
  ]
}
```

## 新增身份线格式

```js
{
  id: "new_line",
  rarity: "SSR",
  icon: "⚡",
  name: "新的爽文标题",
  need: s => s.expression >= 80 && s.rebel >= 70,
  story: {
    identity: "你变成了什么",
    power: "你获得了什么能力",
    place: "场景突然变成什么",
    counter: "爽文反杀",
    highlight: "高光时刻",
    ending: "最终结局",
    quote: "系统判词"
  }
}
```
