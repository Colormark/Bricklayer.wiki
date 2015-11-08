BLView是BL框架的基础类，所有BL组件都基于BLView，任何DOM节点都可以是BLView。  

## 1. 命名规则
当HTML DOM 存有属性bl-view-name时，可以被认为是一个可被控制的BLView。所以需要控制显示和隐藏的BLSenceView、BLSectionView必须有bl-view-name，在一个document里bl-view-name的值必须是唯一的，而且值必须只能使用英文、数字和转义后的特殊字符。

## 2. 样式增强
BL框架为BLView增加了一些常用的样式，注意这些方法只能添加到class中，不支持添加为属性.  
列出如下：  

作用 | 样式名 | 描述
------------- | ------------- | -------------
小圆角 | bl-view-radius-sm  | 微微有些圆角  
圆角 | bl-view-radius  | 圆角 
大圆角 | bl-view-radius-lg  | 大圆角
原型 | bl-view-circle  | 原型 
微微阴影 | bl-view-shadow-sm | 微微阴影，颜色较淡，使用用于card
阴影 | bl-view-shadow | 常规阴影，适合中型体积的box
大阴影 | bl-view-shadow-lg | 大型阴影，适合modal窗口

详见demo