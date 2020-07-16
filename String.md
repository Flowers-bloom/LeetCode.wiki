> ASCII码  
大写字母（A-Z）：65-90  
小写字母（a-z）：97-122  
数字（0-9）：48-57  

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