# REACHFAST - Rating 970

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-06T07:49:06.051Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
	int t, n , k ;
	cin >> t ;
	for(int i=0;i<t;i++){
	    cin >> n >> k ;
	    int arr[n] ; 
	    int sum = 0 ; 
	    for(int j=0;j<n;j++){
	        cin >> arr[j] ; 
	        int a = arr[j] ; 
	        int b = arr[j]+k ; 
	        if(b%7 == 0 ) sum = sum + 1 ;
	        
	    }
	    cout << sum << endl;
	}
	

}
```

---

[View on CodeChef](https://www.codechef.com/problems/REACHFAST)