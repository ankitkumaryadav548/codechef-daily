# FLOORS - Rating 716

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-03T09:52:13.784Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
	int t , x , y , d ;
	cin >> t ; 
	for(int i=0;i<t;i++){
	    cin >> x >> y >> d ;
	    if(abs(x-y)<=d) cout << "Yes" << endl;
	    
	    else cout << "No" << endl;
	}

}

```

---

[View on CodeChef](https://www.codechef.com/problems/FLOORS)