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

## [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/description/)
Given an integer array nums, return an array answer such that `answer[i]` is equal to the product of all the elements of `nums` except `nums[i]`. The product of any prefix or suffix of `nums` is guaranteed to fit in a 32-bit integer. You must write an algorithm that runs in `O(n)` time and without using the division operation.

 
Example 1:
- Input: nums = [1,2,3,4]
- Output: [24,12,8,6]

Example 2:
- Input: nums = [-1,1,0,-3,3]
- Output: [0,0,9,0,0]
 
Constraints:
- 2 <= nums.length <= 105
- -30 <= nums[i] <= 30
The input is generated such that `answer[i]` is guaranteed to fit in a 32-bit integer.

Follow up: Can you solve the problem in `O(1)` extra space complexity? (The output array does not count as extra space for space complexity analysis.)
```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        # this problem could be solved by brute force, if it was not for the requirement of O(n) time complexity
        # for bruteforce
        # lenght = len(nums) # caching to avoid recalculations
        # answer = []
        # for i in range(0, lenght):
        #    product = 1
        #    for j in range(0, lenght):
        #        if i == j:
        #            continue
        #        product = nums[j]*product
        #    
        #    answer.append(product)
        
        #return answer

        # to solve the problem in O(n), a different approach needs to be taken
        # let's note how it works:
        #  ---- i:  0   1  2  3
        #  step 1: |24| 2  3  4 
        #  step 2:  1 |12| 3  4
        #  step 3:  1   2| 8| 4  
        #  step 4:  1   2  3| 6|
        #  NOTE that every result (24, 12, 8, 6) is the result of the product
        #  between the numbers at left and at right of i
        #  for example, in step 3, the expected result is 8, which is the product from
        #  1*2 (left) * 4 (right)
        #  this can be used for the calculation of the result
        #  instead of using 2 nested for loops reaching O(n2), it can use 2 sequence for loops reaching O(2n) which is the same as O(n)
        lenght = len(nums)
        answer = [1]*lenght # starting the final array
        product = 1
        # calculating left products for each i
        for i in range(1, lenght):
            product = product*nums[i-1] # note that starts from index 1, not 0!
            answer[i] = product
        
        product = 1
        answer_right = [1]*lenght # starting the final array
        # calculating the right products for each i
        for i in range(lenght-2, -1,-1): # note that starts from -2 because python lists are 0 indexed and we don`t want to include the last because the calc will do with i+1, also the range goes to -1 because final range is exclusive and -1 is the step
            product = product*nums[i+1]
            answer[i] = answer[i]*product # could split this into answer_right and than later multiply each answer_left and answer_right by each other, but it is also possible to use the already created answer array that was storing answer_left until now
        return answer
```



## [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)
Given an integer array nums, find the subarray which has the largest sum and return its sum.

Example 1:
- Input: nums = [-2,1,-3,4,-1,2,1,-5,4]
- Output: 6
- Explanation: The subarray [4,-1,2,1] has the largest sum 6.

Example 2:
- Input: nums = [1]
- Output: 1
- Explanation: The subarray [1] has the largest sum 1.

Example 3:
- Input: nums = [5,4,-1,7,8]
- Output: 23
- Explanation: The subarray [5,4,-1,7,8] has the largest sum 23.
 

Constraints:
- 1 <= nums.length <= 105
- -104 <= nums[i] <= 104
```python
class Solution:
    def maxSubArray_bruteForce(self, nums: List[int]) -> int:
        # input: integer array nums
        # goal: find subarray with largest sum
        # return: sum, NOT the array
        lenght: int = len(nums)
        if lenght == 1:     # based on constraints that the list will never be empty
            return nums[0]

        # this is the brute force solution and it is O(n2) in time
        array: List[int] = [0, 0]
        current_sum: int = nums[0]
        largest_sum: int = nums[0]

        for i in range(1, lenght):
            for j in range(i, lenght):
                if i == j:
                    current_sum = nums[j]
                else:
                    current_sum = current_sum + nums[j]
                if current_sum > largest_sum:
                    # array = [i, j] # not needed, only for debugging 
                    largest_sum = current_sum
                # print(f"i: {i} / j: {j} / current_sum: {current_sum} / largest_sum: {largest_sum} / array: {array}")

        return largest_sum
    
    def maxSubArray(self, nums: List[int]) -> int:
        # input: integer array nums
        # goal: find subarray with largest sum
        # return: sum, NOT the array
        lenght = len(nums)

        # Dynamic Programming approach
        # Dynamic programming is a technique where you solve problems by breaking them into overlapping subproblems, storing partial results, and reusing them to avoid redundant work.
        # In this problem, DP lets me reuse result from compute of current_sum, reducing the problem to O(n) time.”
        # We track two things:
        #   current_sum = sum of the evaluating subarray 
        #   largest_sum = sum of the best evaluated subarray 

        # Starting from the brute force approach, note that 
        #   nothing happens inside the for i ..., so we can remove one of the loops
        #   the if i == j statement is replaced by max(nums[i], current_sum + nums[i])
        #   the if current_sum > largest_sum is replaced by max(cur_sum, larg_sum)
        # 
        # This way, the following:
        # for i in range(0, lenght):
        #    for j in range(i, lenght):
        #        if i == j:
        #            current_sum = nums[j]
        #        else:
        #            current_sum = current_sum + nums[j]
        # 
        #        if current_sum > largest_sum:
        #            largest_sum = current_sum
        # becomes:
        current_sum = nums[0]
        largest_sum = nums[0]
        for i in range(1, lenght):
            current_sum = max(nums[i], current_sum + nums[i])
            largest_sum = max(current_sum, largest_sum)

        return largest_sum
```