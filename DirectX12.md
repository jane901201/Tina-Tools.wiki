## 環境安裝
https://www.youtube.com/watch?v=Qhk7q06IZhM

<img width="1874" height="1279" alt="image" src="https://github.com/user-attachments/assets/c1e5bdc4-471f-4d7d-8b7e-7138ba63d4f4" />
從別的專案下載時 Clion 要設定的東西

 # 1) Get the repo's local vcpkg (recommended)
  git submodule update --init --recursive

  # If you didn't clone with git/submodules, do this instead:
  # git clone https://github.com/microsoft/vcpkg.git vcpkg

  # 2) Bootstrap vcpkg
  .\vcpkg\bootstrap-vcpkg.bat

  # 3) Install Ninja (if missing)
  winget install Ninja-build.Ninja

  # 4) Configure (this triggers manifest dependency install from vcpkg.json)
  cmake --preset x64-Debug


## Tesselator
GPU Tessellation（リアルタイムレンダリング）

ゲームやリアルタイム描画で言う「テッセレーション」は、通常こちらを指します。

GPU パイプライン内の専用ステージで処理されます：

Hull Shader（制御点の設定）

Tessellator（分割計算）

Domain Shader（最終頂点生成）

👉 特徴

フレームごとに動的に細分化

距離に応じた LOD に最適

高速（並列処理）

つまり DirectX / Vulkan / Metal のハードウェア機能です。

2️⃣ CPU Tessellation（ジオメトリ前処理）

一方、libtess2 や CityGML のようなケースは CPU 側です。

用途は主に：

ポリゴン → 三角形分割（triangulation）

メッシュ生成

データロード時の処理

ナビメッシュ生成

👉 特徴

一度計算して結果を保持

動的 LOD ではない

GPU に送るための準備処理

あなたが今触っている
CityGML / libtess2 / Unigine Mesh 生成
は 完全に CPU Tessellation のカテゴリです。

https://github.com/alongubkin/mosp/blob/master/mosp/media/materials/programs/HLSL/Tessellation.hlsl

## 其他
https://zhuanlan.zhihu.com/p/404792099

// Vertex buffer の中身（GPUメモリ）
Vertex vertices[] = {
    v0, v1, v2
};

// Index buffer の中身（GPUメモリ）
uint32_t indices[] = {
    0, 1, 2
};

commandList->IASetVertexBuffers(...);
commandList->IASetIndexBuffer(...);
commandList->DrawIndexedInstanced(3, 1, 0, 0, 0);

架構
Logger

## 檔案
.fx 昔は主流だったシェーダー統合フォーマット。但現在不太常見了

.hlsl 常見的

## SDK 公開時的處理
### 1) SDK（公開）と Qt（内部）を “モジュール分離” する
配布物の構成例

- EngineSDK（公開）

 - include/Engine/*.h（公開ヘッダ：Qt禁止）

lib/EngineSDK.lib（利用者がリンクする唯一の .lib）

bin/EngineSDK.dll（Qt依存なしが理想）

EngineRuntime（内部/実行時）

bin/EngineRuntime.dll（DXなど）

ToolsQt（内部ツール）

bin/EngineToolsQt.dll

bin/Qt5Core.dll / Qt5Widgets.dll / plugins/...（ここにだけ置く）

Examples

SampleGame.exe（利用者の参考）

ポイント：

利用者は EngineSDK だけ 見える

Qt は Tools 側に閉じる（公開しない）

## 雜項
https://google.github.io/styleguide/cppguide.html#Forward_Declarations

## DX12 跟 DX11 的不同
# DirectX 11 と DirectX 12 のリソースバインド

## 1. DirectX 11 のリソースバインド

DirectX 11 では GPU にリソースを渡す方法は **固定スロット方式**でした。

### 例

```cpp
context->VSSetConstantBuffers(0, 1, &buffer);
context->PSSetShaderResources(0, 1, &texture);
context->PSSetSamplers(0, 1, &sampler);
```

つまり

```
slot 0
slot 1
slot 2
```

という **固定スロットに直接バインド**します。

### 特徴

- API が自動管理
- ドライバのオーバーヘッドが大きい
- CPU 負荷が高い

### Microsoft 公式
https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-resources

---

## 2. DirectX 12 のリソースバインド

DirectX 12 では GPU に渡す **リソースのレイアウトを事前に定義**します。

それが **Root Signature** です。

```
Shader
   │
RootSignature
   │
DescriptorHeap
   │
GPU resource
```

つまり

**シェーダーが使うリソース構造を先に決める設計**です。

---

## 3. Root Signature の役割

Root Signature は

```
Shader が使うリソース定義
```

です。

### 例

```
RootSignature
 ├ ConstantBuffer
 ├ DescriptorTable
 │   └ Texture
 └ Sampler
```

この定義を **Pipeline State Object (PSO)** に紐付けます。

### Microsoft 公式
https://learn.microsoft.com/en-us/windows/win32/direct3d12/root-signatures

---

## 4. なぜ DX12 で追加されたのか

理由は **CPU オーバーヘッド削減**です。

### DirectX 11

```
CPU
 └ ドライバが内部で最適化
```

### DirectX 12

```
CPU
 └ 開発者が明示的に管理
```

### 比較

| DX11 | DX12 |
|-----|-----|
| ドライバが管理 | 開発者が管理 |
| 簡単 | 高性能 |
| CPU負荷高い | CPU負荷低い |

---

## 5. DX12 のパイプライン構造

DX12 では

```
Shader
RootSignature
PipelineStateObject
CommandList
```

という構造になります。

### 図

```
Shader
   │
RootSignature
   │
PipelineStateObject
   │
CommandList
   │
GPU
```

Root Signature は **PSO の一部**になります。

---

## 6. Vulkan との関係

Root Signature は **Vulkan の DescriptorSet に近い概念**です。

| DirectX12 | Vulkan |
|-----------|--------|
| RootSignature | PipelineLayout |
| DescriptorHeap | DescriptorPool |
| DescriptorTable | DescriptorSet |

つまり

**DX12 は Vulkan に近い低レベル API 設計**になりました。

---

## まとめ

- Root Signature は **DirectX12 で新しく導入された**
- DX11 では **固定スロット方式**
- DX12 では **リソースレイアウトを事前定義**
- 目的は **CPU オーバーヘッド削減**

