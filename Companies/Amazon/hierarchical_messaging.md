# LC 1376 - Medium


## Example:
Input:  n = 6,
headID = 2,
manager = [2,2,-1,2,3,3],
informTime = [0,0,3,2,0,0]


 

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