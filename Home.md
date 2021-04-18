# Code Explanation

In cash Registry, the main logic lies behind the mechanism to generate change for an amount. 

## Explanation
For a given amount (N) and limited number of denominations in the registry, the goal is to return the combination with minimum number of denomination which adds to the given amount (N).
Cash Registry has $20, $10, $5, $2 and $1 denomination. Therefore, the approach would be to solve the equation 20A + 10B + 5C + 2D + E = amount where A, B, C, D, E would be the quantity of each denomination and will range from zero to the count available in the registry.

## Time complexity O(N^4)
In order to improve the complexity, the loop boundaries are restricted and easily reduce the complexity by discarding one loop by removing coin with denomination 1. 

## Space complexity O(1)




