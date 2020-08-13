```
1、ASCII码  
大写字母（A-Z）：65-90  
小写字母（a-z）：97-122  
数字（0-9）：48-57  

2、字符串分割函数split（）  
当分割符是【.】【|】【+】【*】时，需要在加上"\\"，例如s.split("\\.")
多字符串分割时，使用[]或|区分，例如s.split("[delimeter1, delimeter2]") 或者 s.split("delimeter1 | delimeter2")
```

# 字符串相乘
## 题目描述
给定两个以字符串形式表示的非负整数 num1 和 num2，返回 num1 和 num2 的乘积，它们的乘积也表示为字符串形式。

示例 1:
```
输入: num1 = "2", num2 = "3"
输出: "6"
示例 2:

输入: num1 = "123", num2 = "456"
输出: "56088"
```

说明：
- num1 和 num2 的长度小于110。
- num1 和 num2 只包含数字 0-9。
- num1 和 num2 均不以零开头，除非是数字 0 本身。
- 不能使用任何标准库的大数类型（比如 BigInteger）或直接将输入转换为整数来处理。

## 题解
由题意知，该题必须不能通过整数计算，所以必须通过数组结果进行迭代求乘积。  
难点有：  
- 进位处理（该题进位处理巧妙，避免了多余判断）
- 从数组中取结果的边界处理（结果的个位位于数组末尾，使得不需要再判断低位的边界）
- 乘积相加（竖式相加，最难点）

```java
class Solution {
    public String multiply(String num1, String num2) {
        if (num1.equals("0") || num2.equals("0")) {
            return "0";
        }

        int len1 = num1.length(), len2 = num2.length();
        int len = len1 + len2;
        int[] mul = new int[len];

        for (int i=len1-1; i>=0; i--) {
            for (int j=len2-1; j>=0; j--) {
                int n = (num1.charAt(i) - '0') * (num2.charAt(j) - '0');
                n += mul[i+j+1]; // 处理当前位的进位

                mul[i+j+1] = n % 10;
                mul[i+j] += n / 10;
            }
        }

        //System.out.println(Arrays.toString(mul));

        StringBuffer s = new StringBuffer();
        int k = 0;
        while (mul[k] == 0) k++;

        for (; k<len; k++) {
            s.append(mul[k]);
        }

        return s.toString();
    }
}
```

# 赎金信
## 题目描述
给定一个赎金信 (ransom) 字符串和一个杂志(magazine)字符串，判断第一个字符串 ransom 能不能由第二个字符串 magazines 里面的字符构成。如果可以构成，返回 true ；否则返回 false。

(题目说明：为了不暴露赎金信字迹，要从杂志上搜索各个需要的字母，组成单词来表达意思。杂志字符串中的每个字符只能在赎金信字符串中使用一次。)

注意：

你可以假设两个字符串均只含有小写字母。
- canConstruct("a", "b") -> false
- canConstruct("aa", "ab") -> false
- canConstruct("aa", "aab") -> true

## 题解
该题巧妙地利用了整形数组结构作为了字母 -> 个数的映射表，通过映射表得出杂志中的字母是否够用。

```java
class Solution {
    public boolean canConstruct(String ransomNote, String magazine) {
        int[] letter = new int[26]; // 小写字母26个

        for (int i=0; i<magazine.length(); i++) {
            char c = magazine.charAt(i);
            letter[c - 'a']++;
        }

        for (int i=0; i<ransomNote.length(); i++) {
            int j = ransomNote.charAt(i) - 'a';
            letter[j]--;

            if (letter[j] < 0) {
                return false;
            }
        }

        return true;
    }
}
```

# 字符串中的第一个唯一字符
## 题目描述
给定一个字符串，找到它的第一个不重复的字符，并返回它的索引。如果不存在，则返回 -1。

示例：
```
s = "leetcode"
返回 0

s = "loveleetcode"
返回 2
```

提示：你可以假定该字符串只包含小写字母。

## 题解
同样使用字母 -> 个数的映射表，但巧妙地存储数组元素的值，即可很好地解决该题。

```java
class Solution {
    public int firstUniqChar(String s) {
        int[] map = new int[26]; // 下标为字母ASCII码值，数组元素值为字符串唯一元素的下标，-1表示不唯一的元素

        for (int i=0; i<s.length(); i++) {
            int j = s.charAt(i) - 'a';

            if (map[j] == 0) {
                map[j] = i+1;
            }else if (map[j] > 0) {
                map[j] = -1;
            } 
        }

        //System.out.println(Arrays.toString(map));

        int k = -1;
        for (int i=0; i<26; i++) {
            if (map[i] > 0) {
                if (k == -1) {
                    k = map[i];
                }else if(map[i] < k) {
                    k = map[i];
                }
            }
        }

        k = (k == -1) ? -1 : k-1;

        return k;
    }
}
```

# 复原IP地址
## 题目描述
给定一个只包含数字的字符串，复原它并返回所有可能的 IP 地址格式。

有效的 IP 地址正好由四个整数（每个整数位于 0 到 255 之间组成），整数之间用 '.' 分隔。

示例:
```
输入: "25525511135"
输出: ["255.255.11.135", "255.255.111.35"]
```

## 题解
该题没有更好的思路，只能采用模拟 + 暴力递归回溯。

```java
class Solution {
    private List<String> res = new ArrayList<>();

    public List<String> restoreIpAddresses(String s) {
        if (s.equals("") || s.length() < 4) {
            return res;
        }

        helper(new ArrayList<>(), s);

        return res;
    }

    private void helper(List<Integer> list, String s) {
        if (list.size() == 4 && s.equals("")) {
            StringBuffer sb = new StringBuffer();

            sb.append(list.get(0));
            for (int i=1; i<4; i++) {
                sb.append('.');
                sb.append(list.get(i));
            }

            res.add(sb.toString());
            return;
        }

        for (int i=1; i<=3; i++) {
            String next = "";

            if (s.length() < i) {
                continue;
            }else if (s.length() > i) {
                next = s.substring(i);
            }

            String str = s.substring(0, i);

            if (str.length() > 1 && str.charAt(0) == '0') {  // 注意像"00"这样的情况
                continue;
            }

            //System.out.println(next);

            int val = Integer.valueOf(str);
            int len = next.length();
            int size = list.size() + 1;

            if (val > 255 || len < 4 - size || len > (4-size)*3) {
                continue;
            }

            list.add(val);

            helper(list, next);
            list.remove(list.size()-1); 
        }
    }
}
```

# 基本计算器 II
## 题目描述
实现一个基本的计算器来计算一个简单的字符串表达式的值。

字符串表达式仅包含非负整数，+， - ，*，/ 四种运算符和空格  。 整数除法仅保留整数部分。

示例 :
```
输入: "3+2*2"
输出: 7

输入: " 3/2 "
输出: 1

输入: " 3+5 / 2 "
输出: 5
```

说明：
- 你可以假设所给定的表达式都是有效的。
- 请不要使用内置的库函数 eval。

## 题解
该题大体思路是使用栈分别存储操作数和操作符，当前操作符比栈顶操作符优先级高时，直接计算。  
由于本题没有括号，所以提供一种只需要一个栈的实现方法。核心在于记录前一个操作符，将+-的操作数直接存储，*/的操作数直接运算。最后，遍历累加栈中的值。

```java
class Solution {
    public int calculate(String s) {
        List<Integer> nums = new ArrayList<>();
        
        int res = 0, tmp = 0;
        char c = '+'; // 第一个数默认是正数
        char[] arr = s.toCharArray();
        
        for (int i=0; i<arr.length; i++) {
            if (arr[i] >= '0') {
                tmp = tmp * 10 + arr[i] - '0';
            }

            if (arr[i] < '0' && arr[i] != ' ' || i+1 == arr.length) { // +-*/和空格的ascii码都小于0
                if (c == '+') {
                    nums.add(0, tmp);
                }else if (c == '-') {
                    nums.add(0, -tmp);
                }else {
                    int t = (c == '*') ? nums.remove(0) * tmp : nums.remove(0) / tmp;
                    nums.add(0, t);
                }
                c = arr[i];  // 记录当前符号
                tmp = 0;     // 归0
            }
        }

        for (int n : nums) {
            res += n;
        }

        return res;
    }
}
```

# 回文子串
## 题目描述
给定一个字符串，你的任务是计算这个字符串中有多少个回文子串。

具有不同开始位置或结束位置的子串，即使是由相同的字符组成，也会被计为是不同的子串。

示例:
```
输入: "abc"
输出: 3
解释: 三个回文子串: "a", "b", "c".

输入: "aaa"
输出: 6
说明: 6个回文子串: "a", "a", "a", "aa", "aa", "aaa".
```

注意:
- 输入的字符串长度不会超过1000。

## 题解
该题如果遍历每一个开始位置和结束位置，时间复杂度为O（n^2）。而采用中心扩展算法，则时间复杂度为O（n）。

```java
class Solution {
    public int countSubstrings(String s) {
        int len = s.length(), ans = 0;

        // 中心扩展算法：字符串中共有2N-1个中心，从每个中心向外扩展计算回文串个数
        for (int i=0; i<=2*len-1; i++) {  // [left, right]之内表示回文串
            int left = i / 2; 
            int right = left + i % 2;

            while (left >= 0 && right < len && s.charAt(left) == s.charAt(right)) { 
                ++ ans;
                -- left;
                ++ right;
            }
        }

        return ans;
    }
}
```

# 平衡括号字符串的最少插入次数
## 题目描述
给你一个括号字符串 s ，它只包含字符 '(' 和 ')' 。一个括号字符串被称为平衡的当它满足：

任何左括号 '(' 必须对应两个连续的右括号 '))' 。
左括号 '(' 必须在对应的连续两个右括号 '))' 之前。
比方说 "())"， "())(())))" 和 "(())())))" 都是平衡的， ")()"， "()))" 和 "(()))" 都是不平衡的。

你可以在任意位置插入字符 '(' 和 ')' 使字符串平衡。

请你返回让 s 平衡的最少插入次数。 

示例 ：
```
输入：s = "(()))"
输出：1
解释：第二个左括号有与之匹配的两个右括号，但是第一个左括号只有一个右括号。我们需要在字符串结尾额外增加一个 ')' 使字符串变成平衡字符串 "(())))" 。

输入：s = "())"
输出：0
解释：字符串已经平衡了。

输入：s = "))())("
输出：3
解释：添加 '(' 去匹配最开头的 '))' ，然后添加 '))' 去匹配最后一个 '(' 。

输入：s = "(((((("
输出：12
解释：添加 12 个 ')' 得到平衡字符串。

输入：s = ")))))))"
输出：5
解释：在字符串开头添加 4 个 '(' 并在结尾添加 1 个 ')' ，字符串变成平衡字符串 "(((())))))))" 。
``` 

提示：
- 1 <= s.length <= 10^5
- s 只包含 '(' 和 ')' 。

## 题解
首先要明白该题并不需要用动态规划。其次，难点在于如何正确地处理情况。

```java
class Solution {
    public int minInsertions(String s) {
        char[] ch = s.toCharArray();
        int ans = 0, left = 0, len = s.length();

        for (int i=0; i<len; i++) {
            if (ch[i] == '(') {
                ++ left;
            }else {
                // 左括号减一
                if (left == 0) {
                    ++ ans;
                }else {
                    -- left;
                }

                // 右侧只有一个右括号情况
                if (i == len - 1 || ch[i+1] == '(') {
                    ++ ans;
                }else {
                    ++ i;
                }
            }
        }

        return ans + left * 2; // 加上未匹配的左括号
    }
}
```