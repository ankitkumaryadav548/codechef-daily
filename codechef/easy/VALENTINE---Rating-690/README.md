# VALENTINE - Rating 690

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-11-30T13:20:31.104Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
	int t , x1 , x2 , y1 , y2 ; 
	cin >> t ; 
	for(int i=0;i<t;i++){
	    cin >> x1 >> y1 >> x2 >> y2 ; 
	    cout << max(abs(x1-x2),abs(y1-y2)) << endl;
	}
}

```

---

[View on CodeChef](https://www.codechef.com/problems/VALENTINE)