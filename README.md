# Living Lab · 客厅布置实验

[打开全屋编辑器](https://liangliangmaoarch-cmyk.github.io/living-lab/)　·　[查看完整电视墙](https://liangliangmaoarch-cmyk.github.io/living-lab/?set=tv&view=studio&face=tv)　·　[浏览品牌图录](https://liangliangmaoarch-cmyk.github.io/living-lab/?brands=1)

在全屋视角里布置一间 30.7 平方米的客厅。选一张沙发，摆上茶几，转到近景检查间距，再换个墙色看黄昏下的效果。

![全屋视角与家具库](preview.jpg)

## 手机扫码

<a href="https://liangliangmaoarch-cmyk.github.io/living-lab/"><img src="qr.png" width="204" height="204" alt="扫码打开 Living Lab 全屋编辑器"></a>

手机上长按家具图片即可拖入客厅。可下载 [高清二维码](qr.png) 或 [印刷用矢量二维码](qr.svg)。

## 从哪里开始

- **换布局**　点画布左上角的「换布局」查看 11 个客厅方案，切换立体图和平面图进行比较。点「应用布局」才会更换场景，也能从「空白客厅」开始。切换后可撤销。
- **看电视墙**　从餐厅方向看进客厅，两侧实墙始终保持原高。打开「设置 → 客厅视角」，可转向电视墙、正面或对面墙。低墙剖视仅影响其他房间。选中的家具被墙体挡住时，点画布内的「转向家具」或「转向电视墙」即可换角度查看。
- **调整工作区**　拖动家具库和画布之间的分隔线改变宽度。双击还原，或选中分隔线后用方向键微调。收起家具库可获得更宽的画布。
- **试摆**　从左侧家具库拖入客厅，或点「添加」寻找空位。手机上长按家具图再拖动。全屋、客厅 3D 与平面使用同一套坐标，越界或重叠的摆放会被拦下。
- **按品牌选**　点左侧「品牌」，手机上点家具库底部的「51 个品牌」，输入「伊姆斯」「野口勇」或型号。32 类、2,000 款家具中，200 款有品牌设计资料，其余 1,800 款为通用布置模型。
- **比尺寸**　点「对比」选 2 至 4 款。拖动任意模型让它们同步旋转，「同一比例」看相对大小，「单件放大」看细节。可单独调色并分享这一组。
- **改材质**　点「材质」更换客厅地面、分面墙、窗帘、窗框及踢脚线。可调色相、饱和度和明度，也能输入 HEX 或 RGB，再把喜欢的配色收藏起来。
- **微调**　选中家具后按 `E` 精调，`R` 转动 15°，方向键移动，`Shift` 加方向键以 1 厘米为步长移动。`G` 切换吸附，`M` 切换尺寸标注。

![四款家具在同一比例下的 3D 对比](compare.jpg)

## 保存和分享

草稿、方案与收藏保存在当前浏览器。换设备、浏览器或网址时，打开「我的方案 → 迁移与备份」，在原站导出方案包，再到新站导入。导入前可以预览新增内容，原草稿会保留。清理浏览器网站数据前请先导出备份。

右上角「分享」生成当前布置的副本。对比窗口里的「分享对比」只带款式和配色。分享链接可由有权访问网站的收件人打开，之后的编辑会留在各自设备。导入的文件在浏览器内解析。

## 直接打开指定视图

将下列参数放在站点首页网址之后。

| 参数 | 打开的内容 |
| --- | --- |
| `?brands=1` | 品牌图录 |
| `?brand=Muuto` | 按品牌筛选的家具库 |
| `?item=eames` | 伊姆斯躺椅的中文详情与 3D 模型 |
| `?compare=eames,panton,outline,noguchi` | 四件家具的对比预览 |
| `?view=studio&color=1` | 客厅近景与自由调色 |
| `?set=tv&view=studio&face=tv` | 预览「木翼视听」里的木翼电视、落地音箱和整面电视墙 |
| `?set=cinema&view=studio&face=tv&look=day` | 从侧面看向完整电视墙，预览「光影剧场」并保留原草稿 |
| `?tour=1` | 客厅漫游 |
| `?lite=1` | 无需 WebGL 2 的兼容模式 |

## 本地运行

这是一个静态站点，资源与渲染代码都在仓库内。请在项目目录启动 HTTP 服务。

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

在浏览器打开 [本地首页](http://127.0.0.1:8080/)。建议使用新版 Safari、Chrome、Edge 或 Firefox。浏览器不支持 WebGL 2 时会启用兼容渲染。

## GitHub Pages 部署

将包含 `index.html` 的目录放在仓库根目录，保留 `.nojekyll`。在仓库 **Settings → Pages** 的 **Build and deployment** 中选 **Deploy from a branch**，选择 `main` 和 `/ (root)`，保存。资源均使用相对路径，可部署在项目子目录。详见 [GitHub Pages 官方说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

| 路径 | 内容 |
| --- | --- |
| `index.html` | 中文界面和入口 |
| `assets/studio.css` | 响应式布局与主题 |
| `assets/studio.js` | 家具建模、摆放约束、材质、视角与方案编辑 |
| `assets/graphics.js` | Three.js 及住宅场景几何工具 |
| `assets/collection.js` | 扩展家具数据 |
| `gallery/` | 按需载入的 2,000 张模型缩略图 |
| `finish/`、`scenes/` | 材质贴图、立体图、平面图与材质方案预览 |

## 设计参考与说明

工作区的选品栏与大画布参考了 [USM 配置器](https://www.usm.com/en-uk/how-to-buy/configurator) 和 [String Planner](https://www.stringfurniture.com/en/design-assistance/string-planner?market=us)，家具图录参考了 [Vitsœ 606 组件目录](https://www.vitsoe.com/gb/606/components)。

[IKEA Kreativ](https://www.ikea.com/ie/en/customer-service/knowledge/articles/964fd6b4-gc40-42g3-843g-07b474600fc7.html) 的家具选中操作与 [Muuto Configurator](https://www.muuto.com/configurator/) 的颜色、旋转、缩放交互为界面设计提供了参考。

「木翼视听」选用了 [Bang & Olufsen Beovision Harmony](https://www.bang-olufsen.com/en/gb/televisions/beovision-harmony) 和 [Muuto Outline](https://www.muuto.com/product/Outline-Sofa-3-Seater) 等设计原型。

品牌与型号用于识别设计原型。家具均为独立制作的示意模型，尺寸、配色和通行空间估算供布置参考。购买或施工前应核对品牌规格与现场实测数据。引用的 Three.js 许可见 [第三方声明](THIRD-PARTY-NOTICES.txt)。
