组件的中英文md文档中，禁止写自定义样式`<style>`，因为里面写的样式是全局样式，很容易污染其他组件，造成影响面很大的全局样式问题。

如果你需要在demo的html元素中编写样式，请直接使用`packages/devui-vue/docs/.vitepress/devui-theme/styles/base.scss`文件中已经定义好的原子样式。

如果不满足你的要求，可以遵循[tailwind](https://tailwindcss.com/docs/display)命名规范，自己按需增加。

# `base.scss`样式简明指南

间距`padding`/`margin`的使用

一共有4个方向：
```
t: top
r: right
b: bottom
l: left
```

7种尺寸：
```
xxs: 4px
xs: 8px
s: 12px
m: 16px
l: 20px
xl: 24px
xxl: 32px
```

怎么使用呢？

举个例子：

我想设置一个元素的`margin-right: 8px`，那么可以这样编写：
```
<div class="mr-xs"></div>
```

`mr-xs`中`-`：
- 中划线左侧的`mr`代表`margin-right`
- 右侧的`xs`对应的是尺寸表中的`xs: 8px`

其他的间距也是一样的。

如果是`left`/`right`/`top`/`bottom`，比如想设置`position: absolute; left: 16px;`，那么可以这样写：

```
<div class="absolute left-m"></div>
```
