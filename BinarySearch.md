# 二分查找
```
对于已排序数组的查找值问题，优先采用二分查找算法  
类似这样的求**最大化最小值**、**最小化最大值**等都可以用二分搜索解决  
```

# 两球之间的磁力
## 题目描述
在代号为 C-137 的地球上，Rick 发现如果他将两个球放在他新发明的篮子里，它们之间会形成特殊形式的磁力。Rick 有 n 个空的篮子，第 i 个篮子的位置在 position[i] ，Morty 想把 m 个球放到这些篮子里，使得任意两球间 最小磁力 最大。

已知两个球如果分别位于 x 和 y ，那么它们之间的磁力为 |x - y| 。  
给你一个整数数组 position 和一个整数 m ，请你返回最大化的最小磁力。
 
示例 ：
```
输入：position = [1,2,3,4,7], m = 3
输出：3
解释：将 3 个球分别放入位于 1，4 和 7 的三个篮子，两球间的磁力分别为 [3, 3, 6]。最小磁力为 3 。我们没办法让最小磁力大于 3 。

输入：position = [5,4,3,2,1,1000000000], m = 2
输出：999999999
解释：我们使用位于 1 和 1000000000 的篮子时最小磁力最大。
```

提示：
- n == position.length
- 2 <= n <= 10^5
- 1 <= position[i] <= 10^9
- 所有 position 中的整数 互不相同 。
- 2 <= m <= position.length

## 题解
该题思想是根据数学先计算出最小磁力的取值范围，然后使用二分查找使最小磁力最大化。

```java
class Solution {
    public int maxDistance(int[] position, int m) {
        Arrays.sort(position);

        int len = position.length, minDis = Integer.MAX_VALUE, maxDis = position[len-1] - position[0];

        if (m == 2) {
            return maxDis;
        }else {
            for (int i=0; i<len-1; i++) {
                if (position[i+1] - position[i] < minDis) {
                    minDis = position[i+1] - position[i];
                }
            }

            int l = minDis, r = maxDis / (m-1); // 计算的最小磁力的取值范围：[l, r) （r处于不确定状态）
            while (l <= r) { // 等于不能少，因为还要验证 l=r 时的最小距离是否满足
                int mid = (l + r) / 2;

                System.out.println(l + " " + r + " " + mid);

                if (check(position, mid, m)) {
                    l = mid+1;
                }else {
                    r = mid-1;
                }
            }

            return l-1; // while循环之后，必将 l > r ，那么 l-1 的值一定是符合题意的
        }
    }

    // 判断 数组中两个元素之差的值大于等于当前最小距离 的个数是否大于等于 m-1
    // 大于等于的话，表示当前的最小距离符合题意
    private boolean check(int[] arr, int dis, int m) {
        int n = 0, pre = arr[0];
        
        for (int i=1; i<arr.length; i++) {
            if (arr[i] - pre >= dis) {
                ++n;
                pre = arr[i];
            }
        }

        return n >= (m-1);
    }
};
```