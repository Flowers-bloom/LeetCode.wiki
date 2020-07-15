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