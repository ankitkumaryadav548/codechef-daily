# TLG - Rating 789

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

_Description not available._

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-09T12:55:40.328Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
    int t ;
    int n[6];
    cin >> t ; 
    for(int j=0;j<t;j++){
        
    int sum1 = 0 ;
    int sum2 = 0 ;
    for(int i=0;i<6;i++){
        cin >> n[i] ; 
        if(i<=2){
            sum1 = sum1 + n[i];
        }
        else sum2 = sum2 + n[i] ; 
    }
    int min1 = min(n[0],min(n[1],n[2]));
    int min2 = min(n[3],min(n[4],n[5]));
    sum1 = sum1 - min1 ; 
    sum2 = sum2 - min2 ; 
    if(sum1 ==  sum2) cout << "Tie" << endl;
    else if(sum1 > sum2) cout << "Alice" << endl;
    else cout << "Bob" << endl;
    }
}

```

---

[View on CodeChef](https://www.codechef.com/problems/TLG)