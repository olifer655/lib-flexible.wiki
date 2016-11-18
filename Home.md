### 使用
`<meta name="format-detection" content="telephone=no, email=no">`

OR

`<meta name="flexible" content="telephone=no, email=no">`

OR

没有特殊注明的情况下：

* iOS下，对于2和3的屏，用2倍的方案，其余的用1倍方案
* 其他设备下，仍旧使用1倍的方案

最终目的：
let scale = 1/window.devicePixelRatio;
`<meta name="flexible" content="initial-scale=scale" maximum-scale=scale  minimum-scale=scale>`

### devicePixelRatio

`window.devicePixelRatio`是设备上物理像素和设备独立像素(dip)的比例。
公式表示就是：`window.devicePixelRatio = 物理像素 / dips`

dip或dp,（device independent pixels，设备独立像素）与屏幕密度有关。dip可以用来辅助区分视网膜设备还是非视网膜设备。
* 非视网膜屏幕的iphone上，屏幕物理像素320像素，独立像素也是320像素，因此，window.devicePixelRatio等于1.
* 在视网膜屏幕的iphone上，屏幕物理像素640像素，独立像素还是320像素，因此，window.devicePixelRatio等于2.

