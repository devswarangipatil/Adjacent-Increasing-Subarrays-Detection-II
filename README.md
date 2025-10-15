# Adjacent-Increasing-Subarrays-Detection-II

Given an array nums of n integers, your task is to find the maximum value of k for which there exist two adjacent subarrays of length k each, such that both subarrays are strictly increasing. Specifically, check if there are two subarrays of length k starting at indices a and b (a < b), where:

Both subarrays nums[a..a + k - 1] and nums[b..b + k - 1] are strictly increasing.
The subarrays must be adjacent, meaning b = a + k.
Return the maximum possible value of k.

A subarray is a contiguous non-empty sequence of elements within an array.

class Solution:
    def maxIncreasingSubarrays(self, nums: List[int]) -> int:
        n, Len, prev, k=len(nums), 1, 0, 0
        for i in range(1, n):
            if nums[i]>nums[i-1]: Len+=1
            else:
                k=max(k, Len//2, min(Len, prev))
                prev=Len
                Len=1
        return max(k, Len//2, min(Len, prev))
        
