![alt text](image-1.png)
基于已有[markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced)项目，补充了 MathJax 公式编号与 `\eqref` 引用支持，适合更强调数学排版的预览场景。

## 带编号公式与引用

定积分\eqref{eq1}：

$$
\begin{equation}
\label{eq1}
\int_0^1 x^2\, \mathrm{d} x = \frac{1}{3}
\end{equation}
$$

欧拉公式\eqref{eq2}：

$$
\begin{equation}
\label{eq2}
\mathrm{e}^{\mathrm{i}\pi}+1=0
\end{equation}
$$

markdown 具体代码如下

```
下面是一个带编号的公式与引用示例：见式 \eqref{eq1}。

$$
\begin{equation}
\label{eq1}
\int_0^1 x^2\, \mathrm{d} x = \frac{1}{3}
\end{equation}
$$

欧拉公式\eqref{eq2}：
$$
\begin{equation}
\label{eq2}
\mathrm{e}^{\mathrm{i}\pi}+1=0
\end{equation}
$$
```

## setting 配置

在 vscode 的全局设置里面使用：

```
"markdown-preview-enhanced.enableMathJaxEquationNumbering": true
"markdown-preview-enhanced.mathRenderingOption": "MathJax",

```

### 与原版的区别

原版 markdown-preview-enhanced 主要提供公式预览，但没有单独的 `enableMathJaxEquationNumbering` 这个开关。

这个分支新增了该配置项，打开后会做两件事：

1. 强制使用 MathJax 渲染，而不是 KaTeX 或其他方案。
2. 给 MathJax 注入 `tags: 'ams'`，从而让 `\begin{equation}...\end{equation}` 自动编号，并支持 `\eqref{...}` 引用。

所以，想要看到式号和引用效果时，除了正文里写 `\label` / `\eqref`，还需要在设置里开启这个开关。

## 安装教程（VS Code）

1. 下载本项目到本地（或直接克隆）。
2. VS Code 打开项目根目录。
3. 安装依赖：
   - 终端进入项目根目录，执行 `npm install`
4. 编译与打包：
   - 执行 `npm run build`
5. 运行扩展：
   - 按 `F5` 启动扩展开发宿主（Extension Development Host）。
6. 在新打开的 VS Code 窗口中，打开任意 Markdown 文件并预览即可。
