# PASSORFAIL - Rating 520

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-03T11:37:58.448Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
	int t , a , b , c ; 
	cin >> t ;
	for(int i=0;i<t;i++){
	    cin >> a >> b >> c ; 
	    int arr[3] = {a , b , c} ; 
	    sort(arr , arr+3);
	    cout << arr[1] << endl;
	    
	}

}

```

---

[View on CodeChef](https://www.codechef.com/problems/PASSORFAIL)