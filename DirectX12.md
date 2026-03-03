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
