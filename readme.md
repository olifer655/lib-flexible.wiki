### 使用
`<meta name="format-detection" content="telephone=no, email=no">`

OR

`<meta name="flexible" content="telephone=no, email=no">`

OR

没有特殊注明的情况下：

* iOS下，对于2和3的屏，用2倍(dpr = 2)的方案，其余的用1(dpr = 1)倍方案
* 其他设备下，仍旧使用1(dpr = 1)倍的方案

最终目的：在页面中创建meta元素

let scale = 1/window.devicePixelRatio;

let width = dpr * window.document.documentElement.getBoundingClientRect().width;

let rem = width / 10;

```
<meta name="flexible" content="initial-scale=scale" maximum-scale=scale  minimum-scale=scale>

window.document.style.fontSize = rem + 'px';
flexible.rem = rem
```
在`readyState `或者`DOMContentLoaded `事件触发的时候，`doc.body.style.fontSize = 12 * dpr + 'px'`。

### devicePixelRatio

`window.devicePixelRatio`是设备上物理像素和设备独立像素(dip)的比例。
公式表示就是：`window.devicePixelRatio = 物理像素 / dips`

dip或dp,（device independent pixels，设备独立像素）与屏幕密度有关。dip可以用来辅助区分视网膜设备还是非视网膜设备。
* 非视网膜屏幕的iphone上，屏幕物理像素320像素，独立像素也是320像素，因此，window.devicePixelRatio等于1.
* 在视网膜屏幕的iphone上，屏幕物理像素640像素，独立像素还是320像素，因此，window.devicePixelRatio等于2.

### getBoundingClientRect

Element.getBoundingClientRect() 返回值是一个`DOMRect`对象。
DOMRect 对象包含了一组用于描述边框的只读属性——left、top、right和bottom，单位为像素。除了 width 和 height 外的属性都是相对于视口的左上角位置而言的。

