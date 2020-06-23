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
代表的なものに頂点シェーダー、ピクセルシェーダーがある。<br/>
## シェーダーを機能させるための準備
シェーダーはGPUメモリ上に存在し、取り決めに従ってGPUメモリに転送された3次元座標等の情報にアクセスしてレンダリング作業をおこなう。<br/>
このGPUメモリに転送された情報をResource（リソース：資源）と呼ぶ。<br/>
CPUの場合メモリを直接参照するが、GPUではレジスタを介した間接的な参照となる。<br/>
Resourceがどこにあり、どのような内容かを記述したメモリ領域が存在し、その情報をb0、b1といったレジスタ番号で指定して参照することになる。<br/>
このResourceの内容を記述したメモリ領域をビューと呼ぶ。<br/>
ビュー以外にも何らかの情報を記述したメモリ領域が存在し、これらを総称してDescripterHeapと呼ぶ。<br/>

![](https://github.com/Takahiro-Kunii/direct-x12/blob/master/doc/shader.png?raw=true)

この取り決めに基づいたGPUメモリ内情報（シェーダー自身も含まれる）構築はCPU側から指示しなければならない。そのためDirectX 12でレンダリングを行うには以下の知識が必要とされる。

* 描画に利用するシェーダーを用意する
* Resourceを用意する
* DescriptorHeapを用意する
* DescriptorHeapの内容部の記述、Resourceとの連結
* レジスタ番号とDescriptorHeapの連結
* シェーダーを指定してのレンダリング指示

