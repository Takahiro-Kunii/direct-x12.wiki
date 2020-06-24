例えば、用意したResourceを深度用として使う記述をDescriptorHeapに書き込む場合、DeviceオブジェクトへのCreateDepthStencilViewメッセージに、深度用であるという記述と、それを書き込み領域、及び結びつけるResourceを指定してGPUメモリ領域を確保する。<br/>
レンダリング書き込み先、深度、定数、テクスチャでメッセージが異なる。

### CreateRenderTargetView 
　Resourceをレンダリング書き込み先として使用する場合。

### CreateDepthStencilView
　Resourceを深度書き込み及び参照先として使用する場合。

### CreateConstantBufferView
　Resourceを定数書き込み及び参照先として使用する場合。

### CreateShaderResourceView
　Resourceをテクスチャ画像書き込み及び参照先として使用する場合。

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/CreatexxxResourceView.png?raw=true)
