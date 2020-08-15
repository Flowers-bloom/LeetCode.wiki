```
二叉树递归问题的关键在于，从小树讨论到大树，从小问题过渡到大问题。确定了小树的递归逻辑，大树问题也就迎刃而解。  

步骤：  
1、确定递归函数返回值  
2、确定递归终止条件  
3、递归结点顺序和具体流程 

常考点：  
1、二叉树的深度（高度）  
2、二叉树不同遍历方式  
2、二叉搜索树的中序遍历（有时需要改成右根左顺序，得到递减序列）    
```

# [验证二叉搜索树](https://github.com/Flowers-bloom/LeetCode/wiki/验证二叉搜索树)
## 题目描述
给定一个二叉树，判断其是否是一个有效的二叉搜索树。

假设一个二叉搜索树具有如下特征：
- 节点的左子树只包含小于当前节点的数。
- 节点的右子树只包含大于当前节点的数。
- 所有左子树和右子树自身必须也是二叉搜索树。  

示例：
```
输入:
    5
   / \
  1   4
     / \
    3   6
输出: false
解释: 输入为: [5,1,4,null,null,3,6]。
     根节点的值为 5 ，但是其右子节点值为 4 。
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

示例：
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

***

# [二叉树展开为链表](https://github.com/Flowers-bloom/LeetCode/wiki/二叉树展开为链表)
## 题目描述
给定一个二叉树，原地将它展开为一个单链表。

示例：
```
例如，给定二叉树

    1
   / \
  2   5
 / \   \
3   4   6
将其展开为：

1
 \
  2
   \
    3
     \
      4
       \
        5
         \
          6
```

# 平衡二叉树
## 题目描述
给定一个二叉树，判断它是否是高度平衡的二叉树。

本题中，一棵高度平衡二叉树定义为：
> 一个二叉树每个节点 的左右两个子树的高度差的绝对值不超过1。

示例 :
```
给定二叉树 [3,9,20,null,null,15,7]

    3
   / \
  9  20
    /  \
   15   7
返回 true 。

给定二叉树 [1,2,2,3,3,null,null,4,4]

       1
      / \
     2   2
    / \
   3   3
  / \
 4   4
返回 false 。
```

## 题解
该题比较抽象，不太容易想到

```java
class Solution {
    public boolean isBalanced(TreeNode root) {
        return getHeight(root) != -1;
    }

    private int getHeight(TreeNode root) {
        if (root == null) {
            return 0;
        }

        int left = getHeight(root.left);
        if (left == -1) return -1;

        int right = getHeight(root.right);
        if (right == -1) return -1;

        //System.out.println(left + " " + right);

        return Math.abs(left - right) > 1 ? -1 : Math.max(left, right) + 1; // -1剪枝
    }
}
```

# 二叉树的最小深度
## 题目描述
给定一个二叉树，找出其最小深度。

最小深度是从根节点到最近叶子节点的最短路径上的节点数量。

说明: 叶子节点是指没有子节点的节点。

示例:
```
给定二叉树 [3,9,20,null,null,15,7],

    3
   / \
  9  20
    /  \
   15   7
返回它的最小深度  2.
```

## 题解
注意该题求的是根结点到最近叶子结点的长度，对于左右子节点某一个为null的情况要另外处理，这与`求树的最大深度`还是有区别的。

```java
class Solution {

    public int minDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }

        // 某一子节点为null时，继续递归
        if (root.left == null && root.right != null) {
            return minDepth(root.right) + 1;
        }

        if (root.right == null && root.left != null) {
            return minDepth(root.left) + 1;
        }

        return Math.min(minDepth(root.left), minDepth(root.right)) + 1;
    }
}
```

# 二叉树的所有路径
## 题目描述
给定一个二叉树，返回所有从根节点到叶子节点的路径。

说明: 叶子节点是指没有子节点的节点。

示例:
```
输入:

   1
 /   \
2     3
 \
  5

输出: ["1->2->5", "1->3"]
解释: 所有根节点到叶子节点的路径为: 1->2->5, 1->3
```

## 题解
注意该题还是以叶节点为终点，而不是null。递归过程中生成字符串，只能借助+连接字符串。

```java
class Solution {
    public List<String> binaryTreePaths(TreeNode root) {
        List<String> res = new ArrayList<>();
        if (root == null) {
            return res;
        }

        traverse(res, root, "");

        return res;
    }

    private void traverse(List<String> list, TreeNode root, String s) {
        if (root.left != null) {
            traverse(list, root.left, s + root.val + "->");
        }

        if (root.right != null) {
            traverse(list, root.right, s + root.val + "->");
        } 

        if (root.left == null && root.right == null) {
            list.add(s + root.val);
        }
    }
}
```

# 二叉搜索树的最近公共祖先
## 题目描述
给定一个二叉搜索树, 找到该树中两个指定节点的最近公共祖先。

百度百科中最近公共祖先的定义为：“对于有根树 T 的两个结点 p、q，最近公共祖先表示为一个结点 x，满足 x 是 p、q 的祖先且 x 的深度尽可能大（一个节点也可以是它自己的祖先）。”

例如，给定如下二叉搜索树:  root = [6,2,8,0,4,7,9,null,null,3,5]
![二叉树形状](https://assets.leetcode-cn.com/aliyun-lc-upload/uploads/2018/12/14/binarysearchtree_improved.png)

示例 :
```
输入: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8
输出: 6 
解释: 节点 2 和节点 8 的最近公共祖先是 6。

输入: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 4
输出: 2
解释: 节点 2 和节点 4 的最近公共祖先是 2, 因为根据定义最近公共祖先节点可以为节点本身。
```

说明:
- 所有节点的值都是唯一的。
- p、q 为不同节点且均存在于给定的二叉搜索树中。

## 题解
该题需要抓住二叉搜索树值的特性来解题。
- 当前节点值都大于p，q节点值时，说明p，q在左子树上
- 当前节点值都小于p，q节点值时，说明p，q在右子树上
- 当前节点值与p，q节点值之差的积小于等于0时，说明该节点就是最近的祖先节点

```java
class Solution {
    private TreeNode ancestor = null;
    
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        getAncestor(root, p, q);

        return ancestor;
    }

    private void getAncestor(TreeNode root, TreeNode p, TreeNode q) {
        if (root == null) {
            return;
        }

        if ((root.val - p.val) * (root.val - q.val) <= 0) {
            ancestor = root;
            return;
        }

        if (root.val - p.val > 0 && root.val - q.val > 0) {
            getAncestor(root.left, p, q);
        }

        if (root.val - p.val < 0 && root.val - q.val < 0) {
            getAncestor(root.right, p, q);
        }
    }
}
```

# 把二叉搜索树转换为累加树
## 题目描述
给定一个二叉搜索树（Binary Search Tree），把它转换成为累加树（Greater Tree)，使得每个节点的值是原来的节点值加上所有大于它的节点值之和。

例如：
```
输入: 原始二叉搜索树:
              5
            /   \
           2     13

输出: 转换为累加树:
             18
            /   \
          20     13
```

## 题解
二叉搜索树的中序遍历是一个递增序列，那么**遍历顺序为右根左时，得到的就是递减序列**。通过一个变量迭代得到较大值的累加和即可。

```java
class Solution {
    int ans = 0; // 较大值的累加和

    public TreeNode convertBST(TreeNode root) {
        if (root != null) {
            convertBST(root.right);

            root.val += ans;
            ans += (root.val - ans);

            convertBST(root.left);

            return root;
        }

        return null;
    }
}
```

# 另一个树的子树
## 题目描述
给定两个非空二叉树 s 和 t，检验 s 中是否包含和 t 具有相同结构和节点值的子树。s 的一个子树包括 s 的一个节点和这个节点的所有子孙。s 也可以看做它自身的一棵子树。

示例 :
```
给定的树 s:

     3
    / \
   4   5
  / \
 1   2
给定的树 t：

   4 
  / \
 1   2
返回 true，因为 t 与 s 的一个子树拥有相同的结构和节点值。

给定的树 s：

     3
    / \
   4   5
  / \
 1   2
    /
   0
给定的树 t：

   4
  / \
 1   2
返回 false。
```

## 题解
该题有一下注意点：
1、检验的是t是否是s的子树，**可能出现已经有父节点值相等的情况**，所以不能使用前序遍历，而应该使用后序遍历
2、先找到目标点，再判断是否是子树，所以有两个递归

```java
class Solution {

    public boolean isSubtree(TreeNode s, TreeNode t) {
        if (s != null) {
            boolean flag = isSubtree(s.left, t) || isSubtree(s.right, t);

            if (flag) {
                return flag;
            }

            if (s.val == t.val) {
                return verify(s, t);
            }
        }

        return t == null;
    }

    // 判断从当前节点开始，t是否是s的子树
    private boolean verify(TreeNode s, TreeNode t) {
        if (s == null && t == null) {
            return true;
        }

        if (s == null || t == null || s.val != t.val) {
            return false;
        }else {
            return verify(s.left, t.left) && verify(s.right, t.right);
        }
    }
}
```

# [好叶子节点对的数量](https://leetcode-cn.com/problems/number-of-good-leaf-nodes-pairs/)
## 题解
该题关键在于如何正确计算出每个结点下左右子树到叶子结点的最小距离。

```java
class Solution {
    private int ans=0;

    public int countPairs(TreeNode root, int distance) {
        dfs(root,distance);
        return ans;
    }

    // dfs() 求当前节点下的 所有叶子结点到其的距离 组成的 List
    private List<Integer> dfs(TreeNode root,int distance){ 
        // 终止条件
        if(root == null)
            return new ArrayList();

        if(root.left==null && root.right==null){
            List<Integer> list = new ArrayList();
            list.add(0);
            return list;
        }

        List<Integer> list = new ArrayList();

        // 保存叶子结点到 root左子树的距离的 List
        List<Integer> left = dfs(root.left,distance);
        for(int it : left){
            if(++it > distance) // ++it：叶子结点到其父节点距离为 1
                continue;
            list.add(it);
        }

        // 保存叶子结点到 root右子树的距离的 List
        List<Integer> right = dfs(root.right,distance);
        for(int it : right){
            if(++it > distance)
                continue;
            list.add(it);
        }

        // 计算root两子树下的叶子结点之间的距离，统计符合的个数。注意计算距离还需要 +2（因为root分别到root.left和root.right的距离未计算）
        for(int l : left){
            for(int r : right){
                //System.out.println(root.val + " " + l + " " + r);

                if(l+r+2 <= distance)
                    ans++;
            }
        }

        return list;
    }
}
```