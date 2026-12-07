# CHEAPFOOD - Rating 496

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-07T05:13:55.167Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
	int t , x , y , z ; 
	cin >> t ; 
	for(int i=0;i<t;i++){
	    cin >> x >> y >> z ; 
	if(z>=(x+y)) cout << 2 << endl ; 
	else if(z>=x && z<(x+y)) cout << 1 << endl ; 
	else cout << 0 << endl;
	}
}

```

---

[View on CodeChef](https://www.codechef.com/problems/CHEAPFOOD)