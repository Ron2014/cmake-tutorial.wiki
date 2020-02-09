# 编译器无法识别C++语法

## 症状

syntax error: identifier '...'

如果这个 ... 是 `std` 或者是 `

```c++
namespace XXX {
};
```

中的`XXX`，以及后面一大片的error，你该注意到，这是编译器无法识别C++语法了。

## 原因

最大的可能是编译器错把C++项目当成C项目来编，因为我用的MSVC，所以可以在界面中查看CompileAs

![](https://github.com/Ron2014/cmake-tutorial/blob/master/images/Snipaste_2020-02-09_11-31-13.png)

对应的指令是

![](https://github.com/Ron2014/cmake-tutorial/blob/master/images/Snipaste_2020-02-09_11-33-32.png)

图中给出的是正确的示范，不正确的方式，是很明显看到 `/TC` 作为编译参数而非 `/TP`。前者代表 `Compile As C`，后者 `Compile As C++`。

此时你可能会翻查 *.vcxproj 文件，但我不建议你这么做。xml中保存的依然是VS中项目配置GUI上对应的内容，我们需要知道的是：

**CMake 怎么生成 \*.vcxproj 的**

我在 CMake 构建目录找到一个 CMakeCache.txt 文件，里面定义了 CMake 生成 *.vcxproj 需要的参数（小框部分：错误示范）

![](https://github.com/Ron2014/cmake-tutorial/blob/master/images/Snipaste_2020-02-09_02-43-21.png)

最终，我在 openssl-cmake 项目中找到一块自杀式的代码。**完全想不通作者这么做的目的**

## 补充

这个症状表现在，项目可以构建（gen）成功，但是编译（build）不成功，也就是说，在跑编译 Command Line 的时候才会报错。所以才可以通过VS打开项目，查看编译结果。