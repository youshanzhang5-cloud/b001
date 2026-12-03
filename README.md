# b001
#include <iostream>

using namespace std;

int main() {
    // 優化輸入輸出速度
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    // 持續讀取直到沒有更多測資 (EOF)
    while (cin >> n) {
        for (int i = 1; i <= n; ++i) {
            cout << i;
            if (i % 3 == 1) {
                cout << "+";
            } else if (i % 3 == 2) {
                cout << "--";
            } else {
                cout << "***";
            }
        }
        cout << "\n";
    }

    return 0;
}
