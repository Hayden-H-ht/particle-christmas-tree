# 冬日微光 · 3D 粒子圣诞树

一个可直接运行的 Three.js 节日互动页面。粒子树、动态灯串、挂饰与飘雪均由本项目中的代码实时生成；无需安装依赖或构建。

## 运行

页面通过 CDN 加载 Three.js 模块，需联网。由于浏览器对本地 `file://` 模块有跨域限制，请在项目目录启动一个静态服务器：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。也可以用 VS Code 的 Live Server 等静态服务器打开 `index.html`。

## 交互

- 拖动场景：旋转圣诞树
- 滚轮：缩放
- 点击灯泡或挂饰：显示随机祝福
- 配色按钮：经典松绿、冰雪蓝、莓果红
- 首次进入：粒子从树底开始向上汇聚，约 4.8 秒完成，顶部透光星最后点亮
- “点亮一份惊喜”：切换配色并让灯光闪耀
- 暂停旋转、关闭飘雪、重置视角、全屏

## 开源参考

实现为原创代码，没有复制或打包以下仓库的代码或素材；参考了它们的 Three.js 圣诞树、粒子环绕与发光星体等视觉方向。参考仓库 `licwits/Threejs-ChristmasTree` 未发现 LICENSE 文件，因此仅参考创意，不复用其代码或模型。

- [licwits/Threejs-ChristmasTree](https://github.com/licwits/Threejs-ChristmasTree)
- [HairuFan/interactive-xmas-tree](https://github.com/HairuFan/interactive-xmas-tree)
- [napkil/ChristmasTree3D](https://github.com/napkil/ChristmasTree3D)
- [timotechnology/christmas-tree](https://github.com/timotechnology/christmas-tree)

运行时依赖 [Three.js](https://github.com/mrdoob/three.js)，通过 jsDelivr CDN 按 MIT 许可证提供。
