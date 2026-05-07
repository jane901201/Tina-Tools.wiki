#ifdef _WIN32

typedef BOOL(WINAPI *GETTOUCHINPUTINFO)(HTOUCHINPUT, UINT, PTOUCHINPUT, int);
typedef BOOL(WINAPI *CLOSETOUCHINPUTHANDLE)(HTOUCHINPUT input);
typedef BOOL(WINAPI *REGISTERTOUCHWINDOW)(HWND, ULONG);

static GETTOUCHINPUTINFO dlGetTouchInputInfo = NULL;
static CLOSETOUCHINPUTHANDLE dlCloseTouchInputHandle = NULL;
static REGISTERTOUCHWINDOW dlRegisterTouchWindow = NULL;

Windows API を「遅延ロード（Dynamic Loading）」

HMODULE D3D11Wrapper::dxgi_handle = NULL; HMODULE D3D11Wrapper::d3d11_handle = NULL; HRESULT(WINAPI *D3D11Wrapper::CreateDXGIFactory) (REFIID, void **) = NULL; HRESULT(WINAPI *D3D11Wrapper::CreateDXGIFactory1) (REFIID, void **) = NULL; HRESULT(WINAPI *D3D11Wrapper::D3D11CreateDevice) (IDXGIAdapter *, D3D_DRIVER_TYPE, HMODULE, UINT, CONST D3D_FEATURE_LEVEL *, UINT, UINT, ID3D11Device **, D3D_FEATURE_LEVEL *, ID3D11DeviceContext **) = NULL;

WinUser


## 找東西
Get-ChildItem -Path . -Filter *.xxx -Recurse
gci . -Filter *.basemat -Recurse