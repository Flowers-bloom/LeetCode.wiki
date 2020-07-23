```
**两个数存在某种特点，并求他们的下标**。这类问题常常要用到哈希表进行存储。
```

# [前K个高频元素](https://github.com/Flowers-bloom/LeetCode/wiki/前K个高频元素)
给定一个非空的整数数组，返回其中出现频率前 k 高的元素。

示例：
```
输入: nums = [1,1,1,2,2,3], k = 2
输出: [1,2]
```
```
输入: nums = [1,1,1,2,2,3], k = 2
输出: [1,2]
```

提示：
- 你可以假设给定的 k 总是合理的，且 1 ≤ k ≤ 数组中不相同的元素的个数。
- 你的算法的时间复杂度必须优于 O(n log n) , n 是数组的大小。
- 题目数据保证答案唯一，换句话说，数组中前 k 个高频元素的集合是唯一的。
- 你可以按任意顺序返回答案。

# 存在重复元素 II
给定一个整数数组和一个整数 k，判断数组中是否存在两个不同的索引 i 和 j，使得 nums [i] = nums [j]，并且 i 和 j 的差的 绝对值 至多为 k。

示例 :
```
输入: nums = [1,2,3,1], k = 3
输出: true

输入: nums = [1,0,1,1], k = 1
输出: true

输入: nums = [1,2,3,1,2,3], k = 2
输出: false
```

## 题解

```java
class Solution {
    public boolean containsNearbyDuplicate(int[] nums, int k) {
        Map<Integer, Integer> map = new HashMap<>();

        for (int i=0; i<nums.length; i++) {
            if (map.containsKey(nums[i]) && Math.abs(map.get(nums[i]) - i) <= k) {
                return true;
            }else {
                map.put(nums[i], i); // 不存在的值，直接存储；存在的值，但不符合的，更新下标
            }
        }

        return false;
    }
}
```