# 题目描述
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

## 题解
这题想不出高效的解决办法，但是简单思路还是有的，那就是使用优先队列不建立k元素大根堆，堆顶即目标元素。

```java
class Solution {

    public int kthSmallest(int[][] matrix, int k) {
        PriorityQueue<Integer> MaxPQ = new PriorityQueue<>(Collections.reverseOrder()); // 大根堆

        for (int[] row : matrix) {
            for (int n : row) {
                MaxPQ.offer(n);

                if (MaxPQ.size() > k) {
                    MaxPQ.remove();
                }
            }
        }

        return MaxPQ.remove();
    }
}
```
