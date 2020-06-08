# 前K个高频元素【简单题】
## 题目描述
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

## 题解
这题考察了哈希表的使用以及排序方法。

我使用两种解法，第一种直接使用`Collections`的排序方法，第二种模仿了LeetCode的题解中使用`PriorityQueue`来构造堆进行排序。

- 解法一
```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        if (nums.length == 1) {
            return nums;
        }
        Map<Integer, Integer> map = new HashMap<>();
        int[] res = new int[k];

        for (int i=0; i<nums.length; i++) {
            if (map.containsKey(nums[i])) {
                map.put(nums[i], map.get(nums[i]) + 1);
            }else { 
                map.put(nums[i], 0);
            }
        }

        List<Map.Entry<Integer, Integer>> list = new ArrayList<>(map.entrySet());

        // Lambda写法：Collections.sort(list, (e1, e2) -> e2.getValue() - e1.getValue());
        Collections.sort(list, new Comparator<Map.Entry<Integer, Integer>>() {
            public int compare(Map.Entry<Integer, Integer> o1, Map.Entry<Integer, Integer> o2) {
                return o2.getValue() - o1.getValue();
            }
        });

        //list.forEach((entry) -> System.out.println(entry.getKey() + " " + entry.getValue()));

        for (int i=0; i<k; i++) {
            res[i] = list.get(i).getKey();
        }

        return res;
    }
}
```

- 解法二
```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> map = new HashMap<>();

        for (int n : nums) {
            map.put(n, map.getOrDefault(n, 0) + 1);
        }

        // PriorityQueue默认小顶堆，且初始容量为11
        // 自定义Comparator，根据输入的key从map中找对应的value，作为权值，根据权值建立大顶堆
        PriorityQueue<Integer> heap = new PriorityQueue<>((key1, key2) -> 
                                            map.get(key2) - map.get(key1));

        for (int key : map.keySet()) {
            heap.offer(key);
        }

        int[] res = new int[k];
        for (int i=0; i<k; i++) {
            res[i] = heap.poll();
        }

        return res;
    }
}
```