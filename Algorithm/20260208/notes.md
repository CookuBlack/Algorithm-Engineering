# Notes

## [3. 无重复字符的最长子串 - 力扣（LeetCode）](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/)

### Title

![image-20260208151642104](./images/image-20260208151642104.png)

### Code

```cpp
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        unordered_set<char> norep;
        int n = s.size();

        // 定义右指针，r初始定义为 -1 因为需要预判下一个字符是否与当前子序列中的字符重复
        int r = -1, ans = 0;
        for(int i = 0;i < n;i ++) {	// i 定义为左指针
            if(i != 0){
                // 右移左指针
                norep.erase(s[i - 1]);
            }
            
            // 判断右指针
            while(r + 1 < n && !norep.count(s[r + 1])){
                // 移动右指针
                norep.insert(s[r + 1]);
                ++r;
            }
            ans = max(ans, r - i + 1);
        }
        return ans;
    }
};
```

### Result

![image-20260208155333596](./images/image-20260208155333596.png)

- **时间复杂度**：$O(N)$
- **空间复杂度**：$O(|\Sigma|)$ 其中 $|\Sigma|$ 为字符串中字符的个数。


## [4. 寻找两个正序数组的中位数 - 力扣（LeetCode）](https://leetcode.cn/problems/median-of-two-sorted-arrays/)

### Title

![image-20260208155740302](./images/image-20260208155740302.png)

### Parse

**示例**：`nums1 = [1, 3]`, `nums2 = [2]`。

假设先将数组进行合并，得到`nums = [1, 2 ,3]`。

要求得中位数，对于有序序列有：

- 若序列长度为 **奇数**，则中位数的位序为 $\lfloor (n + 1) / 2 \rfloor$
- 若序列长度为 **偶数**，则中位数为中间两个位置的数值的均值。

因此，问题转化为了将数组合理的分为两部分，然后再依据序列长度求解中位数即可。



对于两个数组，我们可以把它们各自拆成「左半」和「右半」，然后把两个左半拼在一起、两个右半拼在一起。并使其满足：

- 若总长度为 **奇数**：「总左半」的长度 = 「总右半」的长度 + 1，「总左半」里最大的数 ≤ 「总右半」里最小的数。
- 若总长度为 **偶数**：「总左半」的长度 = 「总右半」的长度，「总左半」里最大的数 ≤ 「总右半」里最小的数。



对于初始的位置，「总左半」长度为 0，可以用 $-\infty$ 表示总左半最大值；同理 「总右半」长度为 0 时，可以用 $+ \infty$ 表示总右半的最小值。



由于给定的数组是有序数列，可以引入**二分**的思想从而优化时间复杂度。**为了减少二分迭代次数，始终对较短的数组做二分。**

### Code

```cpp
class Solution {
public:
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        // 确保nums1 是较短数组
        if(nums1.size() > nums2.size()){
            return findMedianSortedArrays(nums2, nums1);
        }

        int m = nums1.size();   // 短数组长度
        int n = nums2.size();
        int left = 0, right = m;    // 定义二分边界
        int total_left = (m + n + 1) / 2;   // 总左半部分长度

        while(left <= right) {
            int i = (left + right) / 2;  // nums1分割点，表示左边有 i 个元素，这里假设是合并后的数组的左边的元素个数
            int j = total_left - i;     // nums2 分割点，表示右边有 j 个元素，同样是假设合并后的数组的右边的元素个数

            // 处理边界，一下四个变量分别表示各边界的值
            int nums1_left = (i == 0) ? INT_MIN: nums1[i - 1];  // 若左边元素个数为 0，则设置为无穷小
            int nums1_right = (i == m) ? INT_MAX: nums1[i];     // 若右边元素个数为 0，则设置为无穷大
            int nums2_left = (j == 0) ? INT_MIN: nums2[j - 1];
            int nums2_right = (j == n) ? INT_MAX: nums2[j];

            // 调整分割点，前两个if条件是确保左边的数值一定比右边的数值小
            if(nums1_left > nums2_right){   // 不必再与 nums1_right 进行比较，因为已经是升序了
                // nums1 左半部分太大，左移分割点
                right = i - 1;
            }else if(nums2_left > nums1_right){ // 不必再与 nums2_right 进行比较，因为已经是升序了
                // nums2 左半部分太大，右移动分割点
                left = i + 1;
            } else {
                // 找到有效分割点
                int max_left = max(nums1_left, nums2_left);
                int min_right = min(nums1_right, nums2_right);

                // 依总长度确定中位数
                if((m + n) % 2 == 1){
                    return max_left;
                }else{
                    return (max_left + min_right) / 2.0;
                }
            }
        }
        return 0.0;
    }
};
```

### Result

![image-20260208173003264](./images/image-20260208173003264.png)

- **时间复杂度**：$O(log(min(n, m)))$
- **空间复杂度**：$O(1)$ 



## [5. 最长回文子串 - 力扣（LeetCode）](https://leetcode.cn/problems/longest-palindromic-substring/)

### Title

![image-20260208180703918](./images/image-20260208180703918.png)

### Parse

算法思想：**中心扩展法**

字符串 `s` 中的每一个字符都有可能作为中心字符，对于每一个可能的字符进行中心扩展，分为两种可能的中心：

1. 奇数长度的回文数：第 `i` 个字符作为中心向两边扩展。
2. 偶数长度的回文数：第 `i` 个字符与`i + 1`个字符之间的位置作为中心向两边扩展。

每一个中心扩展，扩展到可能的最长的长度。

对于扩展后的回文数进行记录其 **起始点** 以及 **回文数长度**，最后返回最长的回文数即可。

> **可能的难点**：
>
> 当返回文数长度后，由于有两种情况“奇数长度”与“偶数长度”，直观上需要依据两种情况来分别计算起点。得益于c++程序除法是向下取整，因此实际只使用 `start = i - (cur_len - 1) / 2;`即可一并处理两种情况了。

### Code

```cpp
class Solution {
public:
    string longestPalindrome(string s) {
        // 处理边界情况
        if(s.empty() || s.length() == 1) return s;

        int start = 0;      // 起始位置
        int max_len = 1;    // 回文序列长度

        // 遍历每一个可能作为中心的字符
        for(int i = 0;i < s.length(); i++) {
            // 情况一：奇数长度回文，中心为 s[i]
            int len1 = expandAroundCenter(s, i, i);
            // 情况二：偶数回文，中心为s[i] 与 s[i + 1] 之间的位置
            int len2 = expandAroundCenter(s, i, i + 1);

            // 取最大情况
            int cur_len = max(len1, len2);

            // 记录最大的一个回文位置
            if(cur_len > max_len) {
                max_len = cur_len;
                start = i - (cur_len - 1) / 2;
            }
        }
        // 截取最长的回文子串
        return s.substr(start, max_len);
    }

private:
    int expandAroundCenter(const string& s, int l, int r) {
        // 数组不越界就由中心向两边扩展
        while(l >= 0 && r < s.size() && s[l] == s[r]) {
            --l;
            ++r;
        }
        // 退出循环时，判断条件是 s[l] != s[r]，因此会多向外扩展一次。
        return r - l - 1;
    }
};
```

### Result

![image-20260208180527418](./images/image-20260208180527418.png)

- **时间复杂度**：$O(N^2)$
- **空间复杂度**：$O(1)$ 