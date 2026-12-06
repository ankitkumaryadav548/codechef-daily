# SALE - Rating 777

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-06T08:26:59.170Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int t; 
    cin >> t;
    while(t--) {
        int h, x, y; 
        cin >> h >> x >> y; 
        
        // Health remaining after using the special attack
        int remaining_health = h - y;
        
        // Number of normal attacks needed for the remaining health (ceiling division)
        int normal_attacks = (remaining_health + x - 1) / x;
        
        // Total attacks = 1 (special attack) + normal_attacks
        int total_attacks = 1 + normal_attacks;
        
        cout << total_attacks << endl;
    }
    return 0;
}


```

---

[View on CodeChef](https://www.codechef.com/problems/SALE)