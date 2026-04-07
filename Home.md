Welcome to the Tina-Tools wiki!


想把近幾年開發用到的工具/學到的知識整理起來，方便以後觀看

## Unreal

## Unigine
<img width="183" height="320" alt="image" src="https://github.com/user-attachments/assets/e8338031-3826-4a71-817c-9402f2ef2105" />

Ptr

Visualizer

## Blender
https://www.youtube.com/watch?v=XqX5wh4YeRw

``` .obj
//Obj檔
v 0.0 0.0 0.0
v 1.0 0.0 0.0
v 0.0 1.0 0.0

vt 0.0 0.0
vt 1.0 0.0

vn 0.0 0.0 1.0

f 1/1/1 2/2/1 3/1/1
```

## Krita

## Codex
@: 可以叫檔案
test\citygmltest.cpp:62
/skill 顯示目前的 skill

SKILL.md 比較細解的內容
AGENTS 通用規則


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


## .git
worktree

submodule

## 其他
.lib

### bin
bin 是 binary 的縮寫，基本上用來放 .dll 或 .ypd 等等的組合語言檔案

.dll

.pdb

## VS
 1. Rename via Solution Explorer.
  2. Run Find All References/global search for old file name and old include path.
  3. Rebuild immediately to catch missed references.
  4. Keep .vcxproj + .vcxproj.filters under version control and review both diffs together.

### explicit conversion
``` C++
#include <iostream>
using namespace std;

class MyInteger {
public:
    MyInteger(int n) : data(n) {
        cout << "data = " << data << "\n";
    }

    explicit MyInteger(int n) : data(n) { //這樣寫才能避免 implicit conversion
        cout << "data = " << data "\n";   
    }


private:
    int data;
};

int main(){
    MyInteger n1 = 5; //implicit conversion
    MyInteger n2(6);
    return 0;
}
```


