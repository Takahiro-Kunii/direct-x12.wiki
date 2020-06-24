1. GraphicsCommandListオブジェクトへのSetGraphicsRootSignatureメッセージで使いたいSignatureを指定。
1. 　〃　へのSetDescriptorHeapsメッセージで使いたいDescriptorHeapを指定。
1. 　〃　へのSetGraphicsRootDescriptorTableメッセージでSignatureのCD3DX12_ROOT_PARAMETERに結びつけるDescriptorHeap領域を指定。

### GraphicsCommandList
GPUへの命令を保持するオブジェクト
DeviceオブジェクトにCreateCommandListメッセージを送って作成する

### CreateCommandList
CommandAllocatorオブジェクトを受け取りGraphicsCommandListを作成

### CommandAllocator
GPUへの命令を保持するオブジェクト
DeviceオブジェクトにCreateCommandAllocatorを送って作成する

### CreateCommandAllocator
CommandAllocatorオブジェクトを作成

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/CreateDescriptorHeap.png?raw=true)
