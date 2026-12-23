# 万向轮.cn — 万向轮（脚轮）行业资讯黄页

面向万向轮（脚轮）行业的垂直资讯黄页站，覆盖轮径与承载对照、材质与安装选型知识、主流规格目录、品牌与企业名录、产业带分布图谱及实用选型工具。

## 站点信息

| 项 | 值 |
|---|---|
| 线上域名 | 万向轮.cn |
| Punycode | `xn--chq00mv02d.cn` |
| 仓库 | `mfujun2025/wanxianglun`（分支 `main`） |
| 部署方式 | GitHub Pages（legacy build，源为 `main` 分支根目录） |
| 最后更新 | 2026-12-23 |

## 站点结构

共 106 个静态页面：

```
/                     首页（分类导航 + 热销规格 + 速查表 + 品牌与产业带入口）
/category/            产品目录索引（33 个分类维度 + 全规格总表）
  ├─ size-*.html      按轮径（1 / 1.5 / 2 / 2.5 / 3 / 4 / 5 / 6 / 8 / 10 寸）
  ├─ load-*.html      按承载（轻载 / 中载 / 重型）
  ├─ tread-*.html     按胎面材质（PU / TPU / 尼龙 / 橡胶·TPE / 金属 / 特种）
  ├─ mount-*.html     按安装方式（平顶 / 丝杆 / 插杆）
  ├─ type-*.html      按结构类型（定向 / 刹车 / 特种）
  └─ industry-*.html  按应用行业（仓储 / 工厂 / 医疗 / 食品 / 商超 / 家具 / 电子 / 机场）
/products/            31 个规格型号详情页
/guide/               11 篇选型与行业应用长文
/tools/               4 件实用工具（承载计算器 / 轮径换算 / 安装速查 / 材质对照）
/brand/               8 个脚轮品牌黄页条目
/cluster/             10 个万向轮产业带条目
/about/  /contact/    关于本站与联系纠错
```

## 数据覆盖

- **轮径**：10 档（1~10 寸，含毫米精确换算）
- **胎面材质**：10 类（聚氨酯 / 高强聚氨酯 / 尼龙 / 高强尼龙 / 超级人造胶 / 橡胶 / 碳钢 / 不锈钢 / 耐高温 / 导电）
- **安装方式**：4 类（平顶 / 丝杆 / 插杆 / 空颈）
- **行业场景**：8 个（仓储物流 / 工厂车间 / 医疗 / 餐饮食品 / 商超 / 家具家居 / 电子制造 / 机场地勤）
- **规格型号**：31 个，每个含轮径、承载、轮宽、安装高度、偏距、底板孔距、胎面、轴承、轮系结构

## SEO 基础设施

- 每页独立 `title` / `meta description` / `canonical` / OG 标签，**100% 唯一**
- JSON-LD 结构化数据：`WebSite`(1) / `Organization`(9) / `BreadcrumbList`(104) / `ItemList`(33) / `FAQPage`(33) / `Article`(11) / `Product`(31)
- `sitemap.xml`（105 条 URL）、`robots.txt`、`CNAME`、自定义 `404.html`
- 面包屑导航 + 侧栏分类导航构成完整内链网络（约 7000 条内链）
- 纯静态 HTML + 单文件 CSS，无 JS 框架、无外部字体、无第三方请求，首屏加载快

## 本地构建与巡检

构建工具链在 `drafts/`（已 gitignore，不参与部署）：

```bash
python drafts/build.py    # 由 data.py 生成全站静态页面
python drafts/audit.py    # 质量巡检：死链 / 标题唯一 / H1 / canonical / JSON-LD / sitemap
```

当前巡检结果：**0 错误 0 警告**，106 页、7041 条内链全部有效。

### 新增内容的正确姿势

1. 编辑 `drafts/data.py`（产品、分类、文章、品牌、产业带的数据源）
2. 执行 `python drafts/build.py` 重新生成
3. 执行 `python drafts/audit.py` 确认无死链与重复
4. 提交并推送 `main`，Pages 自动重新构建（约 1~2 分钟）

## ⚠️ DNS 配置（待操作）

站点内容已全部部署到 GitHub Pages 并验证可正常服务。**剩余唯一环节是域名 DNS 解析**——当前 `万向轮.cn` 与 `www.万向轮.cn` 的 A 记录仍指向域名停放（"万向轮.cn域名出售"页面）。

需要在**阿里云云解析 DNS**（当前权威 NS：`pk4.22.cn`）执行：

| 主机记录 | 记录类型 | 记录值 | 说明 |
|---|---|---|---|
| `@` | CNAME | `mfujun2025.github.io` | 删除原有两条 A 记录（`154.85.60.150`、`165.154.113.20`） |
| `www` | CNAME | `mfujun2025.github.io` | 同上，删除原 A 记录 |

> GitHub Pages 要求自定义域名使用 CNAME，**不能与 A 记录共存**，必须先删除原 A 记录。

DNS 生效后（约 10 分钟~24 小时），GitHub 会自动签发 Let's Encrypt 证书。随后可在仓库 Settings → Pages 勾选 **Enforce HTTPS**（当前因证书尚未签发而无法通过 API 开启）。

### 验证命令

```bash
# 内容已上线验证（Host 头绕过 DNS）
curl -s -H "Host: xn--chq00mv02d.cn" https://mfujun2025.github.io/ | grep -o '<title>.*</title>'

# DNS 生效后
curl -sI https://xn--chq00mv02d.cn/ | head -3
```

## 免责声明

本站为**第三方行业资讯目录**，非销售方，不为任何具体厂商背书。收录参数依据公开行业标准与主流厂商通用规格体系整理，用于初步选型与询价沟通；实际产品承载会因材质配方、轮宽、轮叉钢板厚度、轴承等级与工况而异，最终参数以厂商当期产品说明书、图纸与实测数据为准，定制型号以双方确认单为准。
