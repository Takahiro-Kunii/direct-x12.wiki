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

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/CreateCommandList.png?raw=true)

### SetGraphicsRootSignature
どのSignatureをシェーダーで使うかを指定する。

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/SetGraphicsRootSignature.png?raw=true)

### SetDescriptorHeaps
どのDescriptorHeapをシェーダーで使うかを指定する。

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/SetDescriptorHeaps.png?raw=true)

### SetGraphicsRootDescriptorTable
どのDescriptorHeapをSignatureの持つCD3DX12_ROOT_PARAMETERが示すレジスタに割り当てるか指定する。

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/SetGraphicsRootDescriptorTable.png?raw=true)

