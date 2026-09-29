# LC 1376 - Medium


## Problem
A company has n employees with IDs 0..n-1. One of them is the head, with ID headID.manager[i] is the direct manager of employee i. The head has
manager[headID] = -1. The reporting relationships form a tree.
The head wants to share urgent news with everyone. The news spreads
down the hierarchy: each employee tells their direct subordinates,
who then tell their own direct subordinates, and so on.
informTime[i] is the number of minutes employee i needs to inform
all of their direct subordinates. Once those minutes pass, every
direct subordinate of i can begin spreading the news further.
Return the number of minutes until every employee has the news.
EXAMPLE 1
  Input:  n = 1, headID = 0, manager = [-1], informTime = [0]
  Output: 0
  Why:    The head is the only employee.
EXAMPLE 2
  Input:  n = 6, headID = 2, manager = [2,2,-1,2,2,2],
          informTime = [0,0,1,0,0,0]
  Output: 1
  Why:    Employee 2 manages everyone else and needs 1 minute
          to tell all of them at once.
EXAMPLE 3
  Input:  n = 6, headID = 2, manager = [2,2,-1,2,3,3],
          informTime = [0,0,3,2,0,0]
  Output: 5
  Why:    2 -> {0,1,3} takes 3 min, then 3 -> {4,5} takes 2 more.
CONSTRAINTS
  1 <= n <= 10^5
  0 <= headID < n
  manager.length == n
  0 <= manager[i] < n, except manager[headID] == -1
  informTime.length == n
  0 <= informTime[i] <= 1000
  informTime[i] == 0 if employee i has no subordinates
  Every employee is guaranteed to be reachable from the head.



## INTUITION:
3 ways of represneting the tree (examples wrt eg3 from above):
1. placing nodes in tree format --> nodes represent which index is their manager --> the already given format
2. nodes as index of manager [2, [0,1,3], [_,_,_,_,4,5]]
3. nodes represent cost [3, [0,0,2], [_,_,_,_,0,0]]

INTUITION 1 --> type 3 is the best --> we will just need to make a simple dfs traversal to get the total time

CHALLENGE 1 --> how to build this tree

INTUITION 2 --> manager is the tree in upward direction - from leaf to root
- hence we can brute force on the array for every path
- just start and keep adding time to inform until the manager is ceo


// Input:  n = 6,
// headID = 2,
// manager = [2,2,-1,2,3,3],
// informTime = [0,0,3,2,0,0]


 

## Approach 1 - Brute --> trace every path from leaf to ceo --> n2 time complexity

```cpp
 class Solution {
 public:
     int numOfMinutes(int n, int headID, vector<int>& manager, vector<int>& informTime) {

        int maxi = INT_MIN;

        for (int i = 0; i < n; i++){
 
            // base case already ceo
            if (i == headID) continue;

            // process it using while loop until the node has "-1"
            int index = i;
            int time = 0;


            // loop until reach ceo
            while(index != -1){

                // add time at current level
                time += informTime[index];
                maxi = max(maxi, time); // update the max time if it is

                // go to parent index
                index = manager[index];
            }
        }

        return maxi;
        
     }
 };
 ```


# Approach 2 - Better - Recursive DFS - O(n) time complexity


### **IMP INTUITION 1**: for any subtree: the max time for its root is going to be = time taken by slowest child + its own inform time


### **IMP INTUITION 2**: the "tike taken by slowest child" can be broken further recursively in the same way


### **IMP INTUITION 3**: 
- for each node we have to go down each of its subnode
- calculate their MAX TIME 

### Algo:
- create a map/list of lists such as:
    key  = manager index
    value = subordinate indexes

- recursive function
    - start from root node -- list with key = headid
    - get one of its ubordinates
    - for each subordinate
        - check for its subordinates
        - IMP --> Calculate worst child
        - return then inform time + the worst child



```cpp
class Solution {

private:
    int dfs(int node, vector<vector<int>>& children, vector<int>& informTime){

        int worst_child = 0;

        // 1. check every child of this node 

        for(auto& child : children[node]){
            // get their max time
            worst_child = max(worst_child, dfs(child, children, informTime));
        }

        // 2. THE MAIN RECURRENCE RELATION
        // - this will FIRST RUN FOR THE LEAF NODE as the for loop will not run BCOZ- it does not have any children
        // - so we effectively will get the inform time for the leaf node (which can be anything)
        // and worst_child as ZERO - as the for loop never ran to change the variables value
        // we return this upwards and value keeps adding on

        return informTime[node] + worst_child;
    }



public:
    int numOfMinutes(int n, int headID, vector<int>& manager, vector<int>& informTime) {
        
        // 1. lets create vector of vectors

        vector<vector<int>> children (n); // we already fill it with n empty vectors

        // 2. fill the hierarchy

        for (int i = 0; i < n; i++){
            
            // i is employee
            // manager[i] is the index of employee who is the boss of i

            // ALSO, we dont push for CEO 
            
            if (manager[i] != -1){
                children[manager[i]].push_back(i);
            }
        }

        // 3. call dfs on the list of CEO
        return dfs(headID, children, informTime);

    }
};







 ```