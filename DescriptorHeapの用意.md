DeviceオブジェクトへのCreateDescriptorHeapメッセージに、どういった種類のResourceを記述するかと、その記述をResource何個分用意するかを指定してGPUメモリ領域を確保する。

### DescriptorHeap
CreateDescriptorHeapで用意したGPUメモリ領域。

### 種類

* レンダーターゲット
* 深度
* 定数、テクスチャ、その他

といったものがある。

### CreateDescriptorHeap
同じ種類のResource記述を、何個分用意するか指定してDescriptorHeapを作成。

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/CreateDescriptorHeap.png?raw=true)
