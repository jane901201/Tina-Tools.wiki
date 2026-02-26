Tesselator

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