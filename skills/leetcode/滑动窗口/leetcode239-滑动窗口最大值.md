# 滑动窗口最大值
[leetcode 239 滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/solutions/543426/hua-dong-chuang-kou-zui-da-zhi-by-leetco-ki6m/?envType=study-plan-v2&envId=top-100-liked)

## 直觉问题：第一反应就是维护一个K长度的优先队列。
    那这里的关键问题是如何删除过期的元素。所以需要找到数据结构，既能按照大小排序，又能快速删除元素。
- 数组  
  性能太差了，频繁的移动元素

## 优先队列
    不限制数组的大小，我们只是为了取最大值，取最大值的时候判断一个是否过期就行？    
- 问题1: 优先队列用哪个，c++中可以使用priority_queue，它的底层原理也是堆，默认是最大堆。
- 问题2: 判断过期，按照nums数组的下标判断就行。那么priority_queue的对象应该是一个std::pair，第一个元素是顺序，第二个元素是数组下标
```cpp
class Solution {
public:
    vector<int> maxSlidingWindow(vector<int>& nums, int k) {
        std::priority_queue<std::pair<int, int>> queue;
        vector<int> res;
        for (int i = 0; i < nums.size() && i < k; ++i) {
            queue.push({nums[i],i});
        }
        if (!queue.empty()) {
            res.push_back(queue.top().first);
        }
        for(int i = k; i < nums.size(); ++i) {
            queue.push({nums[i], i});
            while(queue.top().second <= (i - k)) {
                queue.pop();
            }
            res.push_back(queue.top().first);
        }
        return res;
    }
};
```
- 复杂度分析
    - 空间复杂度：O(n)
    - 时间复杂度：O(nlog(n))

## 单调队列方法
    我们发现当压入数据的时候，比当前数据小的数据肯定不会为最大值。所以可以化简为一个维护一个单调的队列即可
```cpp
class Solution {
public:
    vector<int> maxSlidingWindow(vector<int>& nums, int k) {
        vector<int> result;
        deque<int> window;
        for (int i = 0; i < k && i < nums.size(); ++i) {
            // 弹出比当前值小的数
            while (!window.empty() && nums[i] > nums[window.back()]) {
                window.pop_back();
            }
            window.push_back(i);
        }
        result.push_back(nums[window.front()]);

        // 遍历处理剩余的元素
        for (int i = k; i < nums.size(); ++i) {
            // 弹出比当前值小的数
            while (!window.empty() && nums[i] > nums[window.back()]) {
                window.pop_back();
            }
            window.push_back(i);
            // 弹出过期的头部数据
            while (!window.empty() && window.front() <= (i - k)) {
                window.pop_front();
            }
            // 获取最大值
            result.push_back(nums[window.front()]);
        }
        return result;
    }
};
```
- 复杂度分析
    - 空间复杂度：O(k)
    - 时间复杂度：O(n)

