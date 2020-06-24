DeviceオブジェクトへのCreateCommittedResourceメッセージに、どういった種類のResourceかと、そのサイズを指定することで、そのResource用のGPUメモリ領域を確保する。

### 種類

* レンダーターゲット
* 深度
* 定数
* テクスチャ

といったものがある。
指定するサイズは256バイト境界という制限がある。

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/CreatePipelineState.png?raw=true)
