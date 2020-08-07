# 双指针
```
题型：  
1、快慢指针，比如判断链表是否有环  
2、左右指针：比如二分查找，有序数组  
```

# 判断链表是否有环
采用快慢指针方法。

```java
public class Solution {
    public boolean hasCycle(ListNode head) {
        if (head == null) {
            return false;
        }

        ListNode fast = head, low = head; // 快慢指针，当两指针相遇时，表示链表有环
        while (low != null && fast != null && fast.next != null) {
            low = low.next;
            fast = fast.next.next;
            
            if (low == fast) {
                return true;
            }
        }
        return false;
    }
}
```

# 寻找链表入环点
- 先使用快慢指针，当他们相遇时跳出循环，此时慢指针已进入环中  
- 再使用一个指针从表头一步一步开始遍历，当该指针和慢指针相遇时就是环入口点

```java
public class Solution {
    public ListNode detectCycle(ListNode head) {
     ListNode low=head, fast=head;
             boolean flag = false;
             while (low != null && fast != null && fast.next != null) {
                 low = low.next;
                 fast = fast.next.next;
                 if (low == fast) {
                     flag = true;
                     break;
                 }
             }
             if (!flag) {
                 return null;
             }
             while (true) {
                 if (head == fast) {
                     return head;
                 }
                 head = head.next;
                 fast = fast.next;
             }
         }
    }
```

# 有序数组的平方
## 题目描述
给定一个按非递减顺序排序的整数数组 A，返回每个数字的平方组成的新数组，要求也按非递减顺序排序。

示例 ：
```
输入：[-4,-1,0,3,10]
输出：[0,1,9,16,100]

输入：[-7,-3,2,3,11]
输出：[4,9,9,49,121]
``` 

提示：
- 1 <= A.length <= 10000
- -10000 <= A[i] <= 10000
- A 已按非递减顺序排序

## 题解
一种方法是直接求各元素的平方，然后对数组排序；另一种则是对元素求平方后，将新的元素有序添加到新的数组，实现排序。  
抓住有序数组两端的元素的平方值必定最大，从而实现有序添加。(左右指针法）

```java
class Solution {
    public int[] sortedSquares(int[] A) {
        int i=0, j=A.length-1, k=j;
        int[] res = new int[A.length];

        while (i <= j) {
            if (Math.abs(A[i]) > Math.abs(A[j])) {
                res[k--] = A[i] * A[i];
                ++i;
            }else {
                res[k--] = A[j] * A[j];
                --j;
            }
        }

        return res;
    }
}
```