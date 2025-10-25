# 1716-calculate-money-in-leetcode-bank
daily leetcode challange 
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int totalMoney(int n) {
        int total = 0;
        int weekStart = 1;

        for (int day = 1; day <= n; day++) {
            total += weekStart + (day - 1) % 7;
            if (day % 7 == 0) weekStart++;
        }

        return total;
    }
};
