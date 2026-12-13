# WATERFLOW - Rating 482

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-13T18:00:35.632Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
	int t , a , b , c ; 
	cin >> t ;
	for(int i=0;i<t;i++){
	    cin >> a >> b >> c ; 
	    if(a>(b+c) || b>a+c || c > a+b) cout << "Yes" << endl;
	    else cout << "No" << endl;
	}
	
}

```

---

[View on CodeChef](https://www.codechef.com/problems/WATERFLOW)