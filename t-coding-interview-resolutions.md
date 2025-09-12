# Coding Interview Resolutions
## [Two Sum](https://leetcode.com/problems/two-sum/)
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target. You may assume that each input would have exactly one solution, and you may not use the same element twice. You can return the answer in any order. 

Example 1:
- Input: nums = [2,7,11,15], target = 9
- Output: [0,1]
- Explanation: Because nums[0] + nums[1] == 9, we return [0, 1].

Example 2:
- Input: nums = [3,2,4], target = 6
- Output: [1,2]

Example 3:
- Input: nums = [3,3], target = 6
- Output: [0,1]

Constraints:
- 2 <= nums.length <= 104
- -109 <= nums[i] <= 109
- -109 <= target <= 109
- Only one valid answer exists.

Follow-up: Can you come up with an algorithm that is less than O(n2) time complexity?

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        length = len(nums)  # Cache the length for efficiency

        # Brute-force approach (O(n^2) time, O(1) space):
        # for i in range(length):
        #     for j in range(i + 1, length):
        #         if nums[i] + nums[j] == target:
        #             return [i, j]

        # Optimized approach using a hashmap (O(n) time, O(n) space):
        # The idea: While looping through the numbers to create the hashmap (O(n) loop), search the already existing hashmap (O(1)) if the complement (target - num) to match "target" exists. 
        # If it does, return the indices. Otherwise, add the number and its index to the hashmap.

        hashmap = {}
        for i in range(length):
            complement = target - nums[i]
            # Check if complement exists and is not the same index
            if complement in hashmap:
                return [hashmap[complement], i]
            # Store the index of the current number
            hashmap[nums[i]] = i

        # If no solution is found (shouldn't happen per problem constraints)
        return []
```

## [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/description/)
You are given an array prices where prices[i] is the price of a given stock on the ith day. You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock. Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

Example 1:
- Input: prices = [7,1,5,3,6,4]
- Output: 5
- Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6-1 = 5.
- Note that buying on day 2 and selling on day 1 is not allowed because you must buy before you sell.

Example 2:
- Input: prices = [7,6,4,3,1]
- Output: 0
- Explanation: In this case, no transactions are done and the max profit = 0.

Constraints:
- 1 <= prices.length <= 105
- 0 <= prices[i] <= 104

```python
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        # Problem: Find the maximum profit from buying and selling a stock once.

        # Brute-force approach (O(n^2) time, O(1) space):
        # length = len(prices)
        # max_dif = 0
        # for i in range(length):
        #     for j in range(i, length):
        #         current_dif = prices[j] - prices[i]
        #         if current_dif > max_dif:
        #             max_dif = current_dif
        # return max_dif

        # Optimized approach (O(n) time, O(1) space):
        # Use two pointers: one tracks the lowest price so far, the other iterates through prices to calculate max profit.
        cheapest_price = prices[0]
        max_profit = 0
        length = len(prices)
        for i in range(length):
            current_price = prices[i]
            # Update the cheapest price if a lower price is found
            if current_price < cheapest_price:
                cheapest_price = current_price

            # Calculate profit if sold at current price
            current_profit = current_price - cheapest_price
            # Update max profit if current profit is higher
            if current_profit > max_profit:
                max_profit = current_profit

        return max_profit
```

