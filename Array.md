# 数组
## [两数之和](https://github.com/Flowers-bloom/LeetCode/wiki/两数之和)  

给定一个整数数组 nums 和一个目标值 target，请你在该数组中找出和为目标值的那 两个 整数，并返回他们的数组下标。  
你可以假设每种输入只会对应一个答案。但是，数组中同一个元素不能使用两遍。

示例：
```
给定 nums = [2, 7, 11, 15], target = 9

因为 nums[0] + nums[1] = 2 + 7 = 9
所以返回 [0, 1]
```

-----

# [将有序数组转换为二叉搜索树](https://github.com/Flowers-bloom/LeetCode/wiki/将有序数组转换为二叉搜索树)
## 题目描述
将一个按照升序排列的有序数组，转换为一棵高度平衡二叉搜索树。

本题中，一个高度平衡二叉树是指一个二叉树每个节点 的左右两个子树的高度差的绝对值不超过 1。

示例:
```
给定有序数组: [-10,-3,0,5,9],

一个可能的答案是：[0,-3,9,-10,null,5]，它可以表示下面这个高度平衡二叉搜索树：

      0
     / \
   -3   9
   /   /
 -10  5
```

----


# [从前序与中序遍历序列构造二叉树](https://github.com/Flowers-bloom/LeetCode/wiki/从前序与中序遍历序列构造二叉树)
## 题目描述
根据一棵树的前序遍历与中序遍历构造二叉树。

示例
--

```
例如，给出
前序遍历 preorder = [3,9,20,15,7]
中序遍历 inorder = [9,3,15,20,7]
返回如下的二叉树：

    3
   / \
  9  20
    /  \
   15   7
```

----

# [可获得的最大点数](https://github.com/Flowers-bloom/LeetCode/wiki/可获得的最大点数)
## 题目描述
几张卡牌 排成一行，每张卡牌都有一个对应的点数。点数由整数数组 cardPoints 给出。
每次行动，你可以从行的开头或者末尾拿一张卡牌，最终你必须正好拿 k 张卡牌。
你的点数就是你拿到手中的所有卡牌的点数之和。
给你一个整数数组 cardPoints 和整数 k，请你返回可以获得的最大点数。

示例1：
```
输入：cardPoints = [1,2,3,4,5,6,1], k = 3
输出：12
解释：第一次行动，不管拿哪张牌，你的点数总是 1 。但是，先拿最右边的卡牌将会最大化你的可获得点数。最优策略是拿右边的三张牌，最终点数为 1 + 6 + 5 = 12 。
```
# [有序矩阵中第K小的元素](https://github.com/Flowers-bloom/LeetCode/wiki/有序矩阵中第K小的元素)
## 题目描述
给定一个 n x n 矩阵，其中每行和每列元素均按升序排序，找到矩阵中第 k 小的元素。
请注意，它是排序后的第 k 小元素，而不是第 k 个不同的元素。

示例：
```
matrix = [
   [ 1,  5,  9],
   [10, 11, 13],
   [12, 13, 15]
],
k = 8,

返回 13。
```

提示：  
你可以假设 k 的值永远是有效的，1 ≤ k ≤ n2 。

# 第三大的数
给定一个非空数组，返回此数组中第三大的数。如果不存在，则返回数组中最大的数。要求算法时间复杂度必须是O(n)。

示例 :
```
输入: [3, 2, 1]
输出: 1
解释: 第三大的数是 1.

输入: [1, 2]
输出: 2
解释: 第三大的数不存在, 所以返回最大的数 2 .

输入: [2, 2, 3, 1]
输出: 1
解释: 注意，要求返回第三大的数，是指第三大且唯一出现的数。
存在两个值为2的数，它们都排第二。
```

## 题解
这题在于是否知道可以一次遍历得到数组中前k个最值（k < arr.length）

```java
class Solution {
    public int thirdMax(int[] nums) {
        long n1 = Long.MIN_VALUE, n2 = n1, n3 = n1; // 使用三个变量记录最大的三个值

        for (int e : nums) {
            if (e > n1) {
                n3 = n2;
                n2 = n1;
                n1 = e;
            }else if (e > n2 && e != n1) {
                n3 = n2;
                n2 = e;
            }else if (e > n3 && e != n2 && e != n1) {
                n3 = e;
            }
        }

        return (int)(n3 != Long.MIN_VALUE ? n3 : n1);
    }
}
```

# 数组中的K-diff数对
给定一个整数数组和一个整数 k, 你需要在数组里找到不同的 k-diff 数对。这里将 k-diff 数对定义为一个整数对 (i, j), 其中 i 和 j 都是数组中的数字，且两数之差的绝对值是 k.

示例 :
```
输入: [3, 1, 4, 1, 5], k = 2
输出: 2
解释: 数组中有两个 2-diff 数对, (1, 3) 和 (3, 5)。
尽管数组中有两个1，但我们只应返回不同的数对的数量。

输入:[1, 2, 3, 4, 5], k = 1
输出: 4
解释: 数组中有四个 1-diff 数对, (1, 2), (2, 3), (3, 4) 和 (4, 5)。

输入: [1, 3, 1, 5, 4], k = 0
输出: 1
解释: 数组中只有一个 0-diff 数对，(1, 1)。
```

注意:
- 数对 (i, j) 和数对 (j, i) 被算作同一数对。
- 数组的长度不超过10,000。
- 所有输入的整数的范围在 [-1e7, 1e7]。

## 题解
该题的核心思想还是哈希表。难点在于对diff对的计算和k == 0的处理。

```java
class Solution {
    public int findPairs(int[] nums, int k) {
        if (k < 0) {
            return 0;
        }
        Map<Integer, Integer> map = new HashMap<>(); 

        int ans = 0;
        for (int n : nums) {
            map.put(n, map.getOrDefault(n, 0) + 1);  // 使用map，存储数组的所有唯一值
        }

        for (int n : map.keySet()) {
            if (k == 0 && map.get(n) > 1) {  // k == 0 时直接计算数量 > 1的个数
                ++ ans;
            }else if(k != 0 && map.containsKey(n - k)) { // k != 0 时，对于每个值只需要计算一边即可
                ++ ans;
            }
        }

        return ans;
    }
}
```

# 螺旋矩阵 II
给定一个正整数 n，生成一个包含 1 到 n2 所有元素，且元素按顺时针顺序螺旋排列的正方形矩阵。

示例:
```
输入: 3
输出:
[
 [ 1, 2, 3 ],
 [ 8, 9, 4 ],
 [ 7, 6, 5 ]
]
```

## 题解
该题完全考察数组、循环程序的熟练程序

```java
// 两种方式
class Solution {
    public int[][] generateMatrix(int n) {
        int[][] matrix = new int[n][n];

        int r = 0, c = 0, ans = 1, num = n*n, left = 0, right = n-1;
        while (ans <= num) {
            for (; ans <= num && c <= right; c++) {
                //System.out.println(r + " " + c + " " + ans);
                matrix[r][c] = ans++;
            }

            for (--c, ++r; ans <= num && r < right; r++) {
                //System.out.println(r + " " + c + " " + ans);
                matrix[r][c] = ans++;
            }

            for (; ans <= num && c > left; c--) {
                //System.out.println(r + " " + c + " " + ans);
                matrix[r][c] = ans++;
            }

            for (; ans <= num && r > left; r--) {
                //System.out.println(r + " " + c + " " + ans);
                matrix[r][c] = ans++;
            }

            //System.out.println(r + " " + c);

            ++ r;
            ++ c;
            ++ left;
            -- right;
        }

        return matrix;
    }
}

class Solution {
    public int[][] generateMatrix(int n) {
        int[][] matrix = new int[n][n];

        int r = 0, c = 0, ans = 1, num = n*n, left = 0, right = n-1;
        while (ans <= num) {
            for (; ans <= num && c <= right; c++) {
                //System.out.println(r + " " + c + " " + ans);
                matrix[r][c] = ans++;
            }

            for (++r, --c; ans <= num && r <= right; r++) {
                //System.out.println(r + " " + c + " " + ans);
                matrix[r][c] = ans++;
            }

            for (--r, --c; ans <= num && c >= left; c--) {
                //System.out.println(r + " " + c + " " + ans);
                matrix[r][c] = ans++;
            }

            for (++c, --r; ans <= num && r > left; r--) {
                //System.out.println(r + " " + c + " " + ans);
                matrix[r][c] = ans++;
            }

            //System.out.println(r + " " + c);

            ++ r;
            ++ c;
            ++ left;
            -- right;
        }

        return matrix;
    }
}
```

# 和为K的子数组
## 题目描述
给定一个整数数组和一个整数 k，你需要找到该数组中和为 k 的连续的子数组的个数。

示例 :
```
输入:nums = [1,1,1], k = 2
输出: 2 , [1,1] 与 [1,1] 为两种不同的情况。
```

说明 :
- 数组的长度为 [1, 20,000]。
- 数组中元素的范围是 [-1000, 1000] ，且整数 k 的范围是 [-1e7, 1e7]。

## 题解
思路在于想到使用map优化对于每个i，在前面找到一个连续的序列与其之和为k这个步骤，同时理解sum[j] = sum[i] - k（sum[i]表示数组[0, i]区间的元素之和）。  
此外，难点在于理解**map的实际含义**：**它表示在遍历数组过程中，对于每一个数组元素i，它前面有哪些前缀和以及数量**。并且注意，初始nums[0] + ... + nums[j] = k的情况处理，即要先在map中存入一个(0,1)键值对。

```java
class Solution {
    public int subarraySum(int[] nums, int k) {
        Map<Integer, Integer> map = new HashMap<>();
        map.put(0, 1); // nums[0] + ... + nums[j] = k的情况
        int sum = 0, count = 0;

        for (int n : nums) {
            sum += n;

            if (map.containsKey(sum - k)) {
                count += map.get(sum - k);
            }

            map.put(sum, map.getOrDefault(sum, 0) + 1);
        }

        return count;
    }
}
```

# 和为目标值的最大数目不重叠非空子数组数目
## 题目描述
给你一个数组 nums 和一个整数 target 。

请你返回 非空不重叠 子数组的最大数目，且每个子数组中数字和都为 target 。

示例 ：
```
输入：nums = [1,1,1,1,1], target = 2
输出：2
解释：总共有 2 个不重叠子数组（加粗数字表示） [1,1,1,1,1] ，它们的和为目标值 2 。

输入：nums = [-1,3,5,1,4,2,-9], target = 6
输出：2
解释：总共有 3 个子数组和为 6 。
([5,1], [4,2], [3,5,1,4,2,-9]) 但只有前 2 个是不重叠的。

输入：nums = [-2,6,6,3,5,4,1,2,8], target = 10
输出：3

输入：nums = [0,0,0], target = 0
输出：3
``` 

提示：
- 1 <= nums.length <= 10^5
- -10^4 <= nums[i] <= 10^4
- 0 <= target <= 10^6

## 题解
前缀和题型，思路在于使用map保存数组的前缀和。

```java
class Solution {
    public int maxNonOverlapping(int[] nums, int target) {
        // 前缀和：n[1], n[1] + n[2], n[1] + n[2] + n[3], ...
        Map<Integer, Integer> map = new HashMap<>(); // 数组元素前缀和 => 1

        int sum = 0, count = 0; // sum 前面所有元素之和 

        for (int n : nums) {
            sum += n;

            // sum(0, i) - target = sum(0, j)
            if (sum == target || map.containsKey(sum - target)) { 
                // System.out.println(n);

                ++ count;
                sum = 0;
                map.clear();
            }

            map.put(sum, 1);
        }

        return count;
    }
}
```