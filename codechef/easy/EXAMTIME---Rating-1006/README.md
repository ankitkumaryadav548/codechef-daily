# EXAMTIME - Rating 1006

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

### TCS Examination

Two friends, Dragon and Sloth, are writing a computer science examination series. There are three subjects in this series: $\text{DSA}$, $\text{TOC}$, and $\text{DM}$. Each subject carries $100$ marks.

You know the individual scores of both Dragon and Sloth in all $3$ subjects. You have to determine who got a better rank.

The rank is decided as follows:

- The person with a bigger total score gets a better rank
- If the total scores are tied, the person who scored higher in $\text{DSA}$ gets a better rank
- If the total score and the $\text{DSA}$ score are tied, the person who scored higher in $\text{TOC}$ gets a better rank
- If everything is tied, they get the same rank.
### Input Format
- The first line of input contains a single integer $T$, denoting the number of test cases. The description of $T$ test cases follows.
- The first line of each test case contains three space-separated integers denoting the scores of Dragon in $\text{DSA}$, $\text{TOC}$ and $\text{DM}$ respectively.
- The second line of each test case contains three space-separated integers denoting the scores of Sloth in $\text{DSA}$, $\text{TOC}$ and $\text{DM}$ respectively.
### Output Format
- For each test case, if Dragon got a better rank then output "Dragon", else if Sloth got a better rank then output "Sloth". If there was a tie then output "Tie". Note that the string you output should not contain quotes.
- The output is case insensitive. For example, If the output is "Tie" then "TiE", "tiE", "tie", etc are also considered correct.
### Constraints
- $1 \leq T \leq 1000$
- Each score of both Dragon and Sloth lies between $0$ and $100$.
### Subtasks

 **Subtask #1 (100 points):**  Original constraints

### Sample 1:
Input
Output

```
4
10 20 30
30 20 10
5 23 87
5 23 87
0 15 100
100 5 5
50 50 50
50 49 51

```

```
SLOTH
TIE
DRAGON
DRAGON
```

### Explanation:
- For the first test case, Sloth and Dragon have the same total score but Sloth gets a better rank because he has a higher score in $\text{DSA}$.
- For the second test case, Sloth and Dragon have the same rank because they have the same score among all subjects.
- For the third test case, Dragon gets a better rank because he has a greater total score.
- For the fourth test case, Sloth and Dragon have the same total score and same $\text{DSA}$ score. Dragon gets a better rank because he has a greater $\text{TOC}$ score.

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-10T13:19:56.692Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
	int t , dsa1 , toc1 , dm1 ; 
	cin >> t ;
	for(int i=0;i<t;i++){
	    cin >> dsa1 >> toc1 >> dm1 ; 
	    int sum1 = dsa1+toc1+dm1 ; 
	    int sum2 = 0 ;
	    int arr[3];
	    for(int j=0;j<3;j++){
	        cin >> arr[j];
	        sum2 = sum2 + arr[j];
	    }
	    if(sum1>sum2) cout << "Dragon" ; 
	    else if(sum1 == sum2){
	        if(dsa1>arr[0]) cout << "Dragon" ;
	            else if(dsa1 == arr[0]){
	                if(toc1>arr[1]) cout<< "Dragon";
	                else if(toc1 == arr[1]){
	                    if(dm1 > arr[2]) cout << "Dragon";
	                    else if(dm1 == arr[2]) cout << "TIE";
	                    else cout << "Sloth";
	                }else cout << "Sloth";
	            }
	            else cout << "Sloth";
	        }
	        else cout << "Sloth";
	        
	    cout << endl;
	    }
	    
	    
	
}

```

---

[View on CodeChef](https://www.codechef.com/problems/EXAMTIME)