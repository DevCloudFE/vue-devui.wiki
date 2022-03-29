`code-check`命令用于代码检查，目前包含以下特性：
1. 检查已完成组件的`ESLint`和单元测试
2. 只检查部分组件的`ESLint`和单元测试
3. 只检查组件的部分检查项（比如只检查`ESLint`或只检查单元测试）

## 基本用法

在根目录下执行以下命令，将检查已完成组件的`ESLint`和单元测试

```shell
pnpm cli --filter vue-devui -- code-check
```

## 只检查部分组件

只检查`button`和`card`两个组件的`ESLint`和单元测试

```shell
pnpm cli --filter vue-devui -- code-check -c button,card
```

## 只检查组件的部分检查项

只检查已完成组件的`ESLint`

```shell
pnpm cli --filter vue-devui -- code-check -t eslint
```

只检查已完成组件的单元测试

```shell
pnpm cli --filter vue-devui -- code-check -t unit-test
```

## 组合使用

检查`button`和`card`两个组件的单元测试

```shell
pnpm cli --filter vue-devui -- code-check -c button,card -t unit-test
```

## 帮助文档

执行以下命令可显示`code-check`命令的帮助文档

```shell
pnpm cli --filter vue-devui -- code-check -h
```

