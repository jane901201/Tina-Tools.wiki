C++不能有兩個 main

.hpp .h .cc .cpp

https://github.com/yhirose/cpp-httplib

std::auto_ptr std::unique_ptr ::shared_ptr
https://www.geeksforgeeks.org/cpp/auto_ptr-unique_ptr-shared_ptr-weak_ptr-in-cpp/

https://ithelp.ithome.com.tw/m/articles/10213866

Visual Studio 設定外部 lib 的方式
https://www.youtube.com/watch?v=spvEwgomjeM&t=311s

靜態程式庫與動態程式庫
https://domiyanyue.medium.com/c-development-tutorial-4-static-and-dynamic-libraries-7b537656163e

Visual Studio 環境設定
C:\Program Files\Microsoft Visual Studio\18\Community\VC\Redist\MSVC\14.44.35112\x64\Microsoft.VC143.CRT

static_cast
https://www.geeksforgeeks.org/cpp/static_cast-in-cpp/

unsigned 儲存大於或等於 0 的非負整數

std::vector<int> a = {1,2,3};

std::vector<int> b = std::move(a); // a の内部バッファを b に移動

結果

b → データを所有

a → 有効だが中身は未定義状態（空になることが多い）

## 環境安裝
先裝 msys2
https://www.msys2.org/

先裝 cmake

再裝 vcpkg
