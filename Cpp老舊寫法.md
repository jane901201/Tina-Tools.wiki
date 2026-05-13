## const_cast
const / volatile 修飾子を外す（または付ける）ためのキャスト
const int a = 10;
int* p = const_cast<int*>(&a);
delete[]minB;