这是用 Next.js 展示液态玻璃组件效果的示例。它使用仓库里的组件源码，不安装 npm 上发布的 `liquid-glass-react`。

## 本地运行

从仓库根目录运行：

```bash
npm ci
npm --prefix liquid-glass-example ci
npm --prefix liquid-glass-example run dev
```

打开 [http://localhost:3000](http://localhost:3000) 查看效果。

启动开发服务和执行生产构建前，示例都会自动编译本地组件。开发服务运行期间修改了组件源码，可以在仓库根目录执行 `npm run build:example` 刷新示例使用的产物。

检查示例代码和生产构建：

```bash
npm --prefix liquid-glass-example run lint
npm --prefix liquid-glass-example run build
```
