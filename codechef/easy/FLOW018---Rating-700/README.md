# FLOW018 - Rating 700

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

### Small Factorial

Write a program to find the factorial value of any number entered by the user.

### Input Format

The first line contains an integer  **T**, the total number of testcases. Then  **T**  lines follow, each line contains an integer  **N**.

### Output Format

For each test case, display the factorial of the given number  **N**  in a new line.

### Constraints
- 1 ≤ T ≤ 1000
- 0 ≤ N ≤ 20
### Sample 1:
Input
Output

```
3 
3 
4
5

```

```
6
24
120

```

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-05T12:16:53.466Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;


int main() {
	// your code goes here
	int t ;
	long long n ; 
	cin >> t ;
	for(int i=0;i<t;i++){
	    cin >> n ; 
	    long long res = 1;
	    for(int j=1;j<=n;j++){
	        res = res*j ;
	    }
	    cout << res << endl;
	}

}

```

---

[View on CodeChef](https://www.codechef.com/problems/FLOW018)