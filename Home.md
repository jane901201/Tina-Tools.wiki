Welcome to the Unity-Tools wiki!


想把近幾年開發用到的工具/學到的知識整理起來，方便以後觀看

## Unity
https://blog.csdn.net/pxy006100/article/details/145629036

Zenject

IDragHandler

ContextMenu

## Unreal

## Unigine
<img width="183" height="320" alt="image" src="https://github.com/user-attachments/assets/e8338031-3826-4a71-817c-9402f2ef2105" />

Ptr

## Blender
https://www.youtube.com/watch?v=XqX5wh4YeRw
## Krita

## Codex
@: 可以叫檔案
test\citygmltest.cpp:62
/skill 顯示目前的 skill

## DirectX12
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


## 資料庫
單位
UUID BINARY(16)
python databast dynamic insert key and value 

sql = "UPDATE table SET col1=%s, col2=%s WHERE id=%s" %s後來在填入值

values = (10, 20, "A001")

cursor.execute(sql, values)

https://blog.miniasp.com/post/2023/10/29/git-worktree-manage-multiple-working-directories

## PowerShell
clear

Get-ChildItem | Sort-Object LastWriteTime | Format-Table

Select-String -Path "E:\VS\libcitygml-2.5.3\data\xxx.xml" -Pattern 'gml:id=xxx""' -Context 1,2000

Remove-Item -Recurse -Force

where.exe

curl.exe -I https://www.nuget.org

## CMake
C:\Users\User\Documents\libranies\xerces-c-3.3.0\out\build\x64-Debug
cmake_install可以裝環境在電腦裡

cmake -S . -B build -DCMAKE_PREFIX_PATH="C:/libs/xerces-3.3.0"

cmake -S . -B build -DLIBCITYGML_USE_GDAL=OFF

cmake --build build --config Debug

用 VS 開的 cmake 不能隨意複製開啟，會壞掉

Cmake 的內容還是要先 build 成 vs 版，然後拿出 build 出來的 .dll 檔才能運作

cl /EHsc test.cpp

echo $LASTEXITCODE

設定環境找位置/關不需要的參數
-DCMAKE_PREFIX_PATH=C:/libs/xerces-3.3.0 -DLIBCITYGML_USE_GDAL=OFF

CMakeLists 是用來設定環境的，

cd /d C:\Users\User\Documents\libranies\libcitygml-2.5.3
rmdir /s /q out\build_C\x64-Release

cmake -S . -B out\build_C\x64-Release -G Ninja ^
  -DCMAKE_BUILD_TYPE=Release ^
  -DBUILD_SHARED_LIBS=ON ^
  -DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake ^
  -DLIBCITYGML_USE_GDAL=OFF ^
  -DCMAKE_INSTALL_PREFIX=%cd%\out\install_C\x64-Release

cmake --build out\build_C\x64-Release
cmake --install out\build_C\x64-Release

  cmake -S . -B build-vs2022 -G "Visual Studio 17 2022" -A x64 -T v143 `
    -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake `
    -DLIBCITYGML_DYNAMIC=ON -DLIBCITYGML_USE_GDAL=OFF

  cmake --build build-vs2022 --config Release --target citygml

## vcpkg
./vcpkg

https://blog.csdn.net/weixin_74027669/article/details/139796202

### update
git pull

.\bootstrap-vcpkg.bat

.\vcpkg version

.\vcpkg upgrade --no-dry-run


git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
./bootstrap-vcpkg.sh  # ./bootstrap-vcpkg.bat for Windows
./vcpkg integrate install

<img width="404" height="309" alt="image" src="https://github.com/user-attachments/assets/a5348c5e-f609-4831-a9d5-0d7e539c8a26" />

./vcpkg list

## .git
worktree

submodule

## 其他
.lib

### bin
bin 是 binary 的縮寫，基本上用來放 .dll 或 .ypd 等等的組合語言檔案

.dll

.pdb