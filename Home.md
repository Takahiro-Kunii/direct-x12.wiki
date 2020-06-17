Welcome to the direct-x12 wiki!

# レンダリング
ここでは座標等の3次元情報を元に、2次元画像を作成することをさす。<br/>
3次元空間上の視点の位置、視線方向や、視野範囲といった情報を与えてやれば、その視点から見える物体を描画できる。この作業をレンダリングという。

### 元になる3次元情報
立方体の頂点座標r(x, y, z)は…

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/3d.png?raw=true)

### レンダリングされた2次元画像
2次元画像上のr'(h, v)という座標に変換され立方体の頂点として表示される

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/2d.png?raw=true)

# GPUによるレンダリング
現在では、レンダリングはGPUという専用の装置が担当している。CPUはGPUに対し、レンダリングに必要な情報（視点、物体の位置等）を渡し描画を依頼する。

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/cpu-gpu.png?raw=true)

## CPU、GPU間の情報伝達
一般的に、CPUとGPUでメモリ空間が異なり、必要な情報は転送される必要がある。<br/>
そしてCPUからの描画指令によりGPUが3次元から2次元へのレンダリングをおこなう。

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/cpu-gpu-memory.png?raw=true)

## Direct X
Windowsで、この一連のCPU、GPU間の手続きをおこなうのに利用するフレームワークがDirect X。<br/>
最新バージョンの12では、レンダリング部分が複数の工程に分けられ、それぞれに名前が付けられプログラマブルになっている。<br/>
代表的なものに頂点シェーダー、ピクセルシェーダー。<br/>
## シェーダーを機能させるための準備
シェーダーはGPUメモリ上に存在し、取り決めに従ってGPUメモリの情報にアクセスしてレンダリング作業をおこなう。

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/shader.png?raw=true)

この取り決めに基づいたGPUメモリ内情報（シェーダー自身も含まれる）構築はCPU側から指示しなければならない。

* 描画に利用するシェーダーはどのように用意するか
* レジスタ番号とDescriptorHeap内のビューはどうやって結びつくか
* DescriptorHeapはどうやって用意するか
* DescriptorHeap内のビューはどうやって用意されるか
* DescriptorHeap内のビューとResourceとはどうやって結びつくか
* Resourceはどうやって用意するか

