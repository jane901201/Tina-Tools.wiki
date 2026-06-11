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

## Thread

atomic
単一変数に対するスレッド安全な操作
```C++
#include <atomic>

std::atomic<int> counter = 0;

counter++;  // スレッド安全
```
一度に1つのスレッドだけ通すロック
```C++
#include <mutex>

std::mutex mtx;

void func() {
    std::lock_guard<std::mutex> lock(mtx);
    // この中は1スレッドのみ
}
```

```C++
#include<mutex>
#include<thread>
#include<iostream>

std::mutex g_mutex;
int counter = 0;

void add(){
    for(int i = 0; i < 1000; ++i){
        g_mutex.lock();

        ++counter;

        g_mutex.unlock();
    }
}


int main(){
    std::thread t1(add);
    std::thread t2(add);

    t1.join();
    t2.join();

    std::cout << counter << std::endl;

}
```



## 型別轉換
cast | purpose
-- | --
static_cast | normal conversions
dynamic_cast | safe polymorphic cast
const_cast | remove const
reinterpret_cast | low-level conversion

static_cast
https://www.geeksforgeeks.org/cpp/static_cast-in-cpp/

``` C++
int a = 10;
double b = static_cast<double>(a);

class Base {};
class Derived : public Base {};

Base* b = new Derived(); //這樣寫用 static_cast 沒問題
Derived* d = static_cast<Derived*>(b);

Base* b = new Base();
Derived* d = static_cast<Derived*>(b); //這就不行

Base* b = new Derived();
Derived* d = dynamic_cast<Derived*>(b);
if(d == nullptr) { // 可以確認
}
```

  | static_cast | dynamic_cast
-- | -- | --
チェック | コンパイル時 | 実行時（RTTI）
安全性 | 低い（自己責任） | 高い（失敗を検出）
用途 | 一般的な型変換 | ポリモーフィズム（継承）
速度 | 速い | 遅い

unsigned 儲存大於或等於 0 的非負整數

std::vector<int> a = {1,2,3};

std::vector<int> b = std::move(a); // a の内部バッファを b に移動

結果

b → データを所有

a → 有効だが中身は未定義状態（空になることが多い）

## 環境安裝
先裝 msys2
https://www.msys2.org/

cmake 去官網下載

vcpkg 從 git 裝

## CMake
https://www.youtube.com/watch?v=IBgfeZME2Vw
C:\Users\User\Documents\libranies\xerces-c-3.3.0\out\build\x64-Debug
cmake_install可以裝環境在電腦裡

cmake -S . -B build -DCMAKE_PREFIX_PATH="C:/libs/xerces-3.3.0"

cmake -S . -B build -DLIBCITYGML_USE_GDAL=OFF

cmake --build build --config Debug

Cmake 的內容還是要先 build 成 vs 版，然後拿出 build 出來的 .dll 檔才能運作

cl /EHsc test.cpp

echo $LASTEXITCODE

設定環境找位置/關不需要的參數
-DCMAKE_PREFIX_PATH=C:/libs/xerces-3.3.0 -DLIBCITYGML_USE_GDAL=OFF

### CMakeLists 

是用來設定環境的，

ADD_EXECUTABLE

SET( PRG_SRCS 
citygmltest.cpp 
)

IF( LIBCITYGML_DYNAMIC )
  ADD_DEFINITIONS( -DLIBCITYGML_DYNAMIC )

install(TARGETS citygmltest citygmlconvert RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})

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

### CMakeSettings.json

用來設定各種 bin 跟環境的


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

extern "C" __declspec(dllexport) DWORD NvOptimusEnablement = 0x00000001;
extern "C" __declspec(dllexport) int AmdPowerXpressRequestHighPerformance = 1;
高性能GPU（ディスクリートGPU）を優先して使うようドライバに通知します。


``` C++
//この .cpp からしか使えない

namespace
{
    int counter = 0;

    void helper()
    {
        counter++;
    }
}
```

### 值/指標
項目 | 値メンバ | ポインタ
-- | -- | --
メモリ配置 | 内部 | 外部
new / delete | 不要 | 必要
null 可能 | ❌ | ✅
安全性 | 高い | 低い（管理次第）
パフォーマンス | 高い | 間接参照コストあり
可変サイズ | 不向き | 向いている
共有 | できない | できる
``` C++
CoordinateSystem coordinateSystem;
CoordinateSystem* coordinateSystem;
```

```C++
std::shared_ptr<const Polygon> polygon = geometry.getPolygon(0);
const Polygon& polygon = *geometry.getPolygon(0);
```

```C++
//Vector
v.reserve(10); // メモリだけ確保
v.resize(10);  // 要素を実際に作る
```

### actual object/pointer
```C++
MyClass obj; //object
obj.value = 10;

MyClass* ptr = new MyClass(); //pointer
ptr->value = 10;

```

### 靜態 method
``` C++
//.cpp
Widget::create();

//.h
class WidgetLabel {
public:
 static Widget* create();
};
```

cstdint


型 | 精度 | 用途
-- | -- | --
vec3 | float | 描画・GPU
dvec3 | double | 計算・座標処理

### 參照 &
``` C++
const Polygon3D& poly;
```

### ポインタ *
``` C++
struct TESStesselator* tess;
```

### 設定數值
``` C++
#include <iostream>

void SetValue(int* out_value){
    if(out_value){
        *out_value = 42;
    }
}

int main(){
    int number = 0;
    SetValue(&number);
    std::cout << number << std::endll;
}
```


#### 要注意的點
``` C++
int* a, b; //a → pointer b → int 宣告只有前面的會是 pointer...
```

## 其他
C語言的程式可以直接在C++使用

 Practical options:

  1. Use CMake as source of truth

  - Stop hand-editing .vcxproj/.filters; regenerate project files automatically.

  2. Add a rename/move script (PowerShell)

  - Rename files
  - Update #include paths with rg + replace
  - Update .vcxproj and .vcxproj.filters together

  3. Use C++ refactoring tools/plugins

  - ReSharper C++ or Visual Assist can do safer symbol/file refactors than default VS.

  4. CI check to enforce consistency

  - Script fails build if .vcxproj and .filters are out of sync or old include paths remain.

code review AI 不需要被上傳的重新生成資料

constexpr int Add(int a, int b)
{
    return a + b;
}

constexpr int result = Add(2, 3); // コンパイル時に計算

## Macro
環境是 Cmake 的話，基本上設定會跟著 cmake 的設定跑

### 情境一:ビルドでどちらか一方を選ぶ

cmake
``` cmake
option(USE_VULKAN "Use Vulkan backend" OFF)

if(USE_VULKAN)
 target_compile_definitions(MyTarget PRIVATE RHI_VULKAN=1)
else()
 target_compile_definitions(MyTarget PRIVATE RHI_DX12=1)
endif()
```

C++
``` C++
#if defined(RHI_VULKAN)
 #include "RHI/Vulkan/VulkanDevice.h"
#elif defined(RHI_DX12)
 #include "RHI/DX12/Dx12Device.h"
#else
 #error "Select exactly one RHI backend"
#endif
```

### Plmpl(Opaque pointer)
``` C++
class ToolWindow {
public:
 ToolWindow();
 ~ToolWindow();
 void show();
private:
 struct Impl; //incomplete type
 Impl* impl; // hides Qt members

};
```

## async
``` C++
#include <iostream>
#include <future>

int HeavyTask()
{
    std::this_thread::sleep_for(std::chrono::seconds(2));
    return 42;
}

int main()
{
    std::future<int> result =
        std::async(std::launch::async, HeavyTask);

    std::cout << "Doing something else...\n";

    int value = result.get(); // ここで待機（ブロック）
    std::cout << "Result: " << value << "\n";
}

std::async(std::launch::async, func);        // 必ず別スレッド
std::async(std::launch::deferred, func);     // get() まで実行されない
std::async(func);                            // 実装依存（どちらでも可）

auto future = std::async(std::launch::async, []() {
    throw std::runtime_error("error");
    return 1;
});

try {
    future.get();
}
catch (const std::exception& e) {
    std::cout << e.what();
}


#include <thread>
#include <iostream>

void Work() {
    std::cout << "Hello from worker\n";
}

int main() {
    std::thread t(Work);
    t.join(); // 必須
}

#include <future>
#include <thread>
#include <iostream>

int Heavy(int x) {
    return x * 2;
}

int main() {
    std::packaged_task<int(int)> task(Heavy);
    std::future<int> fut = task.get_future();

    std::thread t(std::move(task), 21); // task をスレッドへムーブ
    t.join();

    std::cout << fut.get() << "\n"; // 42
}

#include <thread>
#include <iostream>

void Work() {
    std::cout << "work\n";
}

int main() {
    std::jthread t(Work); // スコープを抜けると自動 join
}
```

const char* filename = R"(E:\UNIGINE Projects\XML_Test_2_11\xml_datas\berlin_open_data_sample_data.citygml)";

```C++
using high_resolution_clock = steady_clock;
```


像 Unreal / Unity / Frostbite 都避免這種 _In_ 類 macro，
因為：

macro 不安全

macro 不受 type system 保護

IDE refactor 會壞掉

所以現在 現代 C++ API 設計幾乎不用這種 annotation macro。

``` C++
std::array<double, 3> origin = { 0.0, 0.0, 0.0 };
```


## COM
https://learn.microsoft.com/en-us/windows/win32/com/com-technical-overview

## extern

因為C沒有很多C++特性，為了防止衝突而需要

``` C++
extern "C"
{
    // Used to enable the "Agility SDK" components
    __declspec(dllexport) extern const UINT D3D12SDKVersion = D3D12_SDK_VERSION;
    __declspec(dllexport) extern const char* D3D12SDKPath = ".\\D3D12\\";
}
```

## 寫法風格

必要な引数 → 指定

不要な引数 → nullptr

以後設計相關程式也把這些考慮進去

## 例外
noexcept / throw()

Purpose | Explanation
-- | --
API contract | function does not throw exceptions
optimization | compiler can optimize
design | this function avoids exceptions

https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine?application_version=5.0

https://www.reddit.com/r/cpp/comments/17av5eq/c_developers_who_dont_use_exceptions_how_do_you/?utm_source=chatgpt.com

https://gamedev.stackexchange.com/questions/2762/throwing-exceptions-in-c-game-dlls-pros-and-cons?utm_source=chatgpt.com

stack unwinding
RTTI
metadata


引擎通常都禁止 try catch 的傳統寫法

### 一些解釋例外的影片
https://www.youtube.com/watch?v=LorcxyJ9zr4
https://www.youtube.com/watch?v=Oy-VTqz1_58
https://www.youtube.com/watch?v=_Ivd3qzgT7U

## size_t
會根據環境調整 byte 數量
Descriptor heap = 一塊 GPU memory array
ptr += descriptorSize 地址計算

## SIMD
https://www.youtube.com/watch?v=AT5nuQQO96o&t=217s

## typedef/using
``` C++
#include <bit/stdc++.h>

using namespace std;

int main(){
    typedef std::vector<int> vInt; //舊版定義參數的
    using vInt = std::vector<int>; //C++11新增定義參數，可以做更多事

    vInt v;

    v.push_back(190);
    v.push_back(180);
    v.push_back(10);
    v.push_back(10);
    v.push_back(27);
  
    for (auto X : v) {
        cout << X << " ";
    }
  
    return 0;

}
```

enum class 是讓型態更安全的寫法


## 參照/指標/值
方法 | 宣言 | 呼び出し
-- | -- | --
value | void f(int x) | f(a)
pointer | void f(int* x) | f(&a)
reference | void f(int& x) | f(a)

``` C++
void f(int x)  //傳值，傳進去的值不能在 function 裡改變，不可以有 nullptr
void f(int* x) //傳指標，寫成&a，可以在 function 裡改值，可以有 nullptr
void f(int& x) //傳參考，寫成 a，可以在 function 裡改值，不可以有 nullptr
```

## function 的叫法
```C++
CityInfoUI* cityInfoUI = new CityInfoUI();
cityInfoUI->Initial(); //指標用 -> 寫法
```

```C++
CityInfoUI cityInfoUI;
cityInfoUI.Initial(); //物件用 . 寫法
```

```C++
CityInfoUI::Initial(); //function 為 static 時的寫法
```

```C++
BuildingPartInfo() = default; //有預設值
```

## 左值右值
種類 | 意味
-- | --
lvalue | 名前があり、メモリアドレスを持つ
rvalue | 一時的な値、名前がない

```C++
int&& r = 5; //rvalue
```

## 舊寫法/新寫法
```C++
#ifndef VEC3_H //舊，防止重複讀取
#define VEC3_H

#endif

# pragma once //現代的寫法
```

## fallthrough nodiscard maybe_unused
https://zh-blog.logan.tw/2020/07/19/cxx-17-fallthrough-nodiscard-maybe-unused-attribute/

https://tigercosmos.xyz/post/2023/06/c++/stringview/

```C++
ray(const point3& origin, const vec3& direction)
    : orig(origin), dir(direction) {} //只初始化一次，所以速度更快
```

```C++
ray(const point3& origin, const vec3& direction) {
    orig = origin; //會先初始化，之後再代入，會有兩步驟
    dir = direction;
}
```

## default コンパイラに実装を自動生成させる
```C++
class A {
public:
	A() = default;
	~A() = default;
	A(const A&) = default;
};
```
## virtual
```C++
virtual void foo() = 0; //= 0 為必定得實裝此 funciton
```

## forward declaration
「このクラスは存在するよ」とだけ伝える

中身（メンバ）はまだ知らなくてOK

不需要實體只需要指標的時候

```C++
namespace custom_citygml {
	class BuildingPartInfo;
	class TaiwanCityModel;
}
```

## map
特性 | unordered_map | map
-- | -- | --
データ構造 | ハッシュテーブル | 赤黒木
順序 | ❌ なし | ✅ ソート済み
検索 | O(1) 平均 | O(log n)
最悪 | O(n) | O(log n)

## [[maybe-unused]] (void)
https://discourse.llvm.org/t/maybe-unused-vs-attribute-unused-vs-void-var-for-assert-variables/64212

項目 | (void)x; | [[maybe_unused]]
-- | -- | --
何をする？ | 使ったことにする | 未使用でもOKにする
タイミング | 実行文（statement） | 宣言（declaration）
実際に使用扱い？ | ✔ YES | ❌ NO
Cでも使える？ | ✔ YES | ❌（C++17〜）

## QTransform
https://www.cnblogs.com/ITnoteforlsy/p/18148656

好，直接給你完整展開 👍

---

<img width="609" height="263" alt="image" src="https://github.com/user-attachments/assets/bbb03611-263f-4df5-a6bc-606519d909dc" />
---

## bit演算
https://qiita.com/drken/items/7c6ff2aa4d8fce1c9361

實際上會用到的地方

```C++
//這樣可以讓 GUI 的排版同時一起作用 | 是可以讓這些數字結合的方式
const int gui_flags = Unigine::Gui::ALIGN_OVERLAP 
                    | Unigine::Gui::ALIGN_LEFT 
                    | Unigine::Gui::ALIGN_TOP;
```

```
	pointer->addCallback(
		Unigine::Gui::RELEASED,
		MakeCallback(this, static_cast<void (CameraControlUI::*)(Unigine::WidgetPtr)>(&CameraControlUI::resetPointerPosition))
	);

```


## Log
```C++
Unigine::Log::message(
	"Pointer screen position: (%d, %d), origin: (%.2f, %.2f), delta: (%.2f, %.2f)\n",
	pointer->getScreenPositionX(), //如果實際為 int, %.2f 會顯示不出來，要寫 %d
	pointer->getScreenPositionY(),
	origin_pointer_screen_position.x,
	origin_pointer_screen_position.y,
	delta_x,
	delta_y
);
```

## unused
```C++
(void)sender; //這樣寫能防止警告跳出來
```

```C++
mutable volatile int lock; 
```

## volatile
最適化を抑制するためのキーワードです。

コンパイラに対して「この値は外部から変更される可能性がある」と伝える
毎回メモリから読み書きする（レジスタにキャッシュしない）

主な用途：

マルチスレッド（※ただし完全な同期ではない）
ハードウェアレジスタ
割り込み処理

👉 ただし重要：
volatile は スレッド安全を保証しない
（atomic や mutex の代わりにはならない）

## mutable
```C++
class A {
public:
    void func() const {
        lock = 1; // allowed because of mutable
    }

private:
    mutable int lock;
};
```
通常は const 関数ではメンバを書き換えられませんが、
mutable を付けると例外的に変更可能になります。

## Const
基本上標記為 const 的 function，裡面的值不能被更改
```C++
class A {
public:
    void func() const {
        x = 10; // ❌ エラー
    }

private:
    int x;
};
```
例外
```C++
class A {
public:
    void func() const {
        x = 10; // ⭕ OK
    }

private:
    mutable int x;
};

class A {
public:
    void func() const {
        *ptr = 10; // ⭕ OK（中身は変更できる）
    }

private:
    int* ptr;
};
```

### std::all_of, std::any_of, std::none_of
https://en.cppreference.com/cpp/algorithm/all_any_none_of

### 算CPU時間
```C++
m_start_at = std::chrono::high_resolution_clock::now();

m_XXX->update(m_player);

m_end_at = std::chrono::high_resolution_clock::now();

m_label->setText(
	String::format(
		u8"%s\nXXX update time: %d",
		m_label->getText(),
		std::chrono::duration_cast<std::chrono::microseconds>(
			m_end_at - m_start_at
		).count()
	)
);
```

### lambda
```C++
int count = 0;

auto countAdjacentRepeats = [&](const Vector<vec2>& points) -> int
{
    count++;
};

//[&] 参照渡し //[=] 値渡し //[count] count だけ値渡し
// -> int 明確的回傳值指定
```
參考的值需要在 constructor 初始化的時候就被創建

### friend class

