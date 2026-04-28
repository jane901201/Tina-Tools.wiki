自訂 triplet
https://learn.microsoft.com/en-us/vcpkg/concepts/triplets

vcpkg.json
之後開發專案時，用來處理版本問題

cd /d "E:\Projects\common"

"vcpkg\vcpkg.exe" install ^
  --x-manifest-root="E:\Projects\common\vcpkg_manifest" ^
  --x-install-root="E:\Projects\common\vcpkg\installed"