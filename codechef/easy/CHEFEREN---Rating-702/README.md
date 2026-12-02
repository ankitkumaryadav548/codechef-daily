# CHEFEREN - Rating 702

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-02T11:19:48.294Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    // your code goes here
    int t;
    cin >> t;
    while(t--){
        int s, x, y, z;
        cin >> s >> x >> y >> z;
        
        int free_space = s - (x + y);
        
        // If free space is already greater than or equal to Z, we delete 0 apps
        if(free_space >= z){
            cout << 0 << "\n";
        }
        // If deleting one app (either X or Y) gives enough space
        else if(free_space + x >= z || free_space + y >= z){
            cout << 1 << "\n";
        }
        // Otherwise, we must delete both apps
        else {
            cout << 2 << "\n";
        }
    }
    return 0;
}
```

---

[View on CodeChef](https://www.codechef.com/problems/CHEFEREN)