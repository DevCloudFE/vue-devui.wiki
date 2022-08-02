官网：[https://vue-devui.github.io/](https://vue-devui.github.io/)
报告bug/提交建议：[https://github.com/DevCloudFE/vue-devui/issues](https://github.com/DevCloudFE/vue-devui/issues)

## 快速开始

```
# 安装 vue-devui
npm i vue-devui @devui-design/icons

# 引入组件库插件
import DevUI from 'vue-devui';
import 'vue-devui/style.css';
import '@devui-design/icons/icomoon/devui-icon.css';

createApp(App).use(DevUI).mount('#app');

# 使用
<d-button>确定</d-button>
```

参考官网快速开始文档：[https://vue-devui.github.io/quick-start/](https://vue-devui.github.io/quick-start/)

## 测试内容

主要测试组件功能、样式是否正常，建议按照以下顺序进行测试：
- 测试组件`默认行为`(基础功能/样式)
- 测试组件各个`单独的api`对应的功能是否正常
- 测试`api之间的组合`使用时功能是否正常
- 测试`api边界值`的情况表现是否正合理

比如 [DatePickerPro](https://vue-devui.github.io/components/date-picker-pro/) 这个组件

默认情况下

```
<d-date-picker-pro v-model="datePickerProValue" />
```


