# 链表
## 反转链表
反转一个单链表。

示例:
```
输入: 1->2->3->4->5->NULL
输出: 5->4->3->2->1->NULL
```

题解：
最佳解法：原地反转
```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode(int x) { val = x; }
 * }
 */
class Solution {
    public ListNode reverseList(ListNode head) {
        if (head == null) {
            return head;
        }

        ListNode pre = head, cur = head.next, rear;
        while (cur != null) {
            rear = cur.next;

            cur.next = pre;
            pre = cur;
            cur = rear;
        }

        head.next = null; // 注意别落

        return pre;
    }
}
```

# 反转链表 II
## 题目描述
反转从位置 m 到 n 的链表。请使用一趟扫描完成反转。

说明:
1 ≤ m ≤ n ≤ 链表长度。

示例:
```
输入: 1->2->3->4->5->NULL, m = 2, n = 4
输出: 1->4->3->2->5->NULL
```

## 题解
千万不要定式思维，**并不是所有反转都适用就地反转方式**。该部分反转采用**将值取出，然后不断前插**的方式。  
举例：m = 2, n = 4    
1->2->3->4->5  
1->3->2->4->5  
1->4->3->2->5  

```java
class Solution {
    public ListNode reverseBetween(ListNode head, int m, int n) {
        if (head == null || head.next == null || m == n) {
            return head;
        }

        ListNode pre = new ListNode(0);
        ListNode cur = head, tmp1, tmp2;
        pre.next = head;
        head = pre;
        int i=1;

        while (m > i) {
            pre = pre.next;
            cur = cur.next;
            ++i;
        }

        i = n-m;
        while (i > 0) {
            tmp1 = cur.next;
            cur.next = tmp1.next;

            tmp2 = pre.next; // 提前保存pre的next结点
            pre.next = tmp1;
            tmp1.next = tmp2;
            --i;
        }

        return head.next;
    }
}
```

# 两两交换链表中的节点
## 题目描述
给定一个链表，两两交换其中相邻的节点，并返回交换后的链表。

你不能只是单纯的改变节点内部的值，而是需要实际的进行节点交换。

示例:
```
给定 1->2->3->4, 你应该返回 2->1->4->3.
```

## 题解
注意难点在于不能遗失的部分链表。我的思路是，先在表头加一个节点，用来避免后面链表的遗失问题。

```java
class Solution {
    public ListNode swapPairs(ListNode head) {
        if (head == null) {
            return head;
        }

        ListNode pre = new ListNode(0); // 创建一个辅助表头节点
        ListNode cur = head, rear;
        pre.next = head;
        head = pre;

        while (cur != null && cur.next != null) {
            rear = cur.next;

            cur.next = rear.next; // 提前保存后面的链表首结点
            pre.next = rear;
            rear.next = cur;

            pre = cur;
            cur = pre.next;
        }

        return head.next;
    }
}
```

# 删除排序链表中的重复元素 II
## 题目描述
给定一个排序链表，删除所有含有重复数字的节点，只保留原始链表中**没有重复出现**的数字。

示例 1:
```
输入: 1->2->3->3->4->4->5
输出: 1->2->5
```

示例 2:
```
输入: 1->1->1->2->3
输出: 2->3
```

## 题解
该题的关键也在于创建一个表头辅助结点帮助删除重复元素。

```java
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        if (head == null) {
            return head;
        }
 
        ListNode pre = new ListNode(0); // 创建辅助表头节点
        ListNode cur = head, rear;
        pre.next = head;
        head = pre;

        while (cur != null && cur.next != null) {
            rear = cur.next;

            if (cur.val == rear.val) {
                while (rear != null && cur.val == rear.val) { // 遍历到不同值的结点处
                    rear = rear.next;
                }

                pre.next = rear;
                cur = rear;
            }else {
                pre = pre.next;
                cur = cur.next;
            }
        }

        return head.next;
    }
}
```

# 分隔链表
## 题目描述
给定一个链表和一个特定值 x，对链表进行分隔，使得所有小于 x 的节点都在大于或等于 x 的节点之前。

你应当保留两个分区中每个节点的初始相对位置。

示例:
```
输入: head = 1->4->3->2->5->2, x = 3
输出: 1->2->2->4->3->5
```

## 题解
该题不再是原地转换，而是将链表拆分成一个小于x，一个大于等于x的两个链表，再连接起来得到目标。

```java
class Solution {
    public ListNode partition(ListNode head, int x) {
        if (head == null) {
            return head;
        }

        ListNode left = new ListNode(0);
        ListNode right = new ListNode(0);
        ListNode cur = head, tmp = right; 
        head = left; 

        while (cur != null) {
            if (cur.val < x) {
                left.next = cur;
                left = left.next;
            }else {
                right.next = cur;
                right = right.next;
            }

            cur = cur.next;
        }

        right.next = null;  
        left.next = tmp.next;

        return head.next;
    }
}
```