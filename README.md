# 王朝建筑装饰 · DYNASTY — 官方网站

埃及开罗的室内设计 / 精装施工 / 定制家具公司官网，单页静态站点，中文 / English / العربية 三语切换（含 RTL）。

- 在线地址：https://dynastygroup-egypt.github.io/dynasty-website/
- 技术：纯静态 HTML + CSS + 原生 JS，无构建步骤，直接由 GitHub Pages 托管

## 目录结构

```
index.html                         整个站点（样式与脚本内联）
assets/                            图片与商业注册证 PDF
  hero-lobby.jpg                   首屏
  team-review.jpg                  关于 · 现场审图
  office-open.jpg  boardroom.jpg   案例 · 办公
  retail.jpg                       案例 · 展陈
  villa-majlis.jpg                 案例 · 住宅
  restaurant.jpg                   案例 · 餐饮
  furniture.jpg  showroom.jpg      案例 · 家具
  detail-brass.jpg                 工艺 · 节点细节
  factory.jpg                      工厂横幅
  dynasty-commercial-register.pdf  商业注册证原件
```

## 修改联系方式

联系方式写在 `index.html` 的“联系”板块里（电话 / WhatsApp / 邮箱三行为 `<a>` 链接），
同时页面脚本顶部有同一份配置，供询价表单拼装 `mailto` 使用：

```js
const CONTACT = {
  phone: "+20 115 706 3255",
  tel: "+201157063255",
  whatsapp: "201157063255",
  email: "Dynastydbd@gmail.com"
};
```

换号码时两处都要改（HTML 三行链接 + 这段配置）。

## 修改文案

所有文案集中在 `index.html` 末尾的 `const T = { zh: {...}, en: {...}, ar: {...} }`。
键名一一对应，改一处即可同时生效于页面元素（`data-i18n` / `data-i18n-html`）。

## 替换图片

把同名文件放进 `assets/` 覆盖即可，建议宽度 1600px、JPEG 质量 80 左右。
案例图建议 4:3；首屏图建议 16:9。

## 部署

仓库 `main` 分支根目录即发布内容。推到 GitHub 后 Pages 会自动重新构建
（Settings → Pages → Source: Deploy from a branch → main / root）。

## 内容说明

- 公司登记信息取自埃及商业登记局签发的商业注册证（CR 237657）。
- 案例页图片为设计效果表现（rendering），非竣工实景照片，页面已注明。
- 三个语言版本的文案均为人工撰写，可根据实际项目更新。
