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
