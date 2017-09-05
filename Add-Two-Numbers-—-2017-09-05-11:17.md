### 一、原题
> You are given two _**non-empty**_ linked lists representing two nonnegative integers. The digits are stored in reverse order and each of their nodes contains a single digit. Add the two numbers and return it as a linked list.
You may assume the two numbers do not contain any leading zero, except the number 0 itself.    

**Example:**
```
Input:    
  First List: 5->6->3  // represents number 563    
  Second List: 8->4->2 //  represents number 842    
Output    
  Resultant list: 1->4->0->5  // represents number 1405    
```

### 二、我的解决
```javascript
/**
 * Definition for singly-linked list.
 * function ListNode(val) {
 *     this.val = val;
 *     this.next = null;
 * }
 */
/**
 * @param {ListNode} l1
 * @param {ListNode} l2
 * @return {ListNode}
 */
var addTwoNumbers = function(l1, l2) {
  var flag = true,
      tmp = 0,    //when the sum is greater than 10, tmp = 1; else tmp = 0
      result = [],
      cl1 = l1,
      cl2 = l2
  while(flag){
      if(!cl1 && !cl2 && !tmp){
          return result
      }
      var plus = (cl1.val || 0) + (cl2.val || 0) + tmp
      if(plus >= 10){
          plus -= 10
          tmp = 1
      }else {
          tmp = 0
      }
      result.push(plus)
      cl1 = cl1.next || 0
      cl2 = cl2.next || 0
  }
};
```
> 在这里要注意，网站的测试数据是： 输入为对象，形式是`{val: 1, next: {val: 5, next: null}}`， 输出为数组 `[1, 5]`。我的函数耗时在`200ms`到`250ms`

### 社区案例
> 逛了一遍社区，并没有找到更有明显优势的函数，在结果图表那里，基本上所有提交的运行耗时都在`200ms`左右，所以大概就这样了。有更优解记得@我。