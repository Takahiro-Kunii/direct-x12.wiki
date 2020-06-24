DeviceオブジェクトへのCreateCommittedResourceメッセージに、どういった種類のResourceかと、そのサイズを指定することで、そのResource用のGPUメモリ領域を確保する。

### 種類

* レンダーターゲット
* 深度
* 定数
* テクスチャ

といったものがある。

### CreateCommittedResource
定数用のResourceを用意する場合、指定するサイズは256バイト境界という決まりがある。

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/CreateCommittedResource.png?raw=true)
