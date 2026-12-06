# CHN15A - Rating 520

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-06T07:15:11.501Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
	int t , a , b ; 
	cin >> t ;
	for(int i=0;i<t;i++){
	    cin >> a >> b ; 
	    if(a==b) cout << "=";
	    else if(a>b) cout << ">";
	    else cout << "<";
	    cout << endl;
	}

}

```

---

[View on CodeChef](https://www.codechef.com/problems/CHN15A)