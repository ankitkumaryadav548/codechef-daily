# SINGLEUSE - Rating 777

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-06T07:57:31.172Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
	int t , a , b , k ; 
	cin >> t ; 
	for(int i=0;i<t;i++){
	    cin >> a >> b >> k  ;
	    int c = abs( b-a ); 
	    if(c%k != 0) cout << c/k +1 ;
	    else cout << c/k ; 
	    cout << endl;
	}

}

```

---

[View on CodeChef](https://www.codechef.com/problems/SINGLEUSE)