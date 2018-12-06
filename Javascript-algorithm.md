## [algorithm](https://www.thatjsdude.com/interview/js1.html)
1. Verify a prime number?
1. Find all prime factors of a number?
1. Get nth Fibonacci number?
1. Find the greatest common divisor of two numbers?
1. Remove duplicate members from an array?
1. Merge two sorted array?
1. Swap two numbers without using a temp variable?
1. Reverse a string in JavaScript?
1. Reverse words in a sentence?
1. Reverse words in place?
1. Find the first non repeating char in a string?
1. Remove duplicate characters from a sting?
1. Verify a word as palindrome?
1. Generate random between 5 to 7 by using defined function.
1. Find missing number from unsorted array of integers.
1. Check whether any two numbers in an array sums to a given number?
1. Find the largest sum of any two elements?
1. Total number of zeros from 1 upto n?
1. Match substring of a sting?
1. Create all permutation of a string?

## 十大排序算法

### Bubble sort

冒泡排序是一种简单的排序算法。它重复地走访过要排序的数列，一次比较两个元素，如果它们的顺序错误就把它们交换过来。走访数列的工作是重复地进行直到没有再需要交换，也就是说该数列已经排序完成。这个算法的名字由来是因为越小的元素会经由交换慢慢“浮”到数列的顶端。

- 比较相邻的元素。如果第一个比第二个大，就交换它们两个；
- 对每一对相邻元素作同样的工作，从开始第一对到结尾的最后一对，这样在最后的元素应该会是最大的数；
- 针对所有的元素重复以上的步骤，除了最后一个；
- 重复步骤1~3，直到排序完成。

1. the first method which I though

```Javascript
function bubbleSort(arr){
    var len = arr.length;
    for(var i=0; i<len-1; i++){
        for(var j=i+1; j<len; j++){
            if(arr[i] > arr[j]){
                var temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }
    }
}
```

1. the second method someoone though

```Javascript
function bubbleSort(arr) {
    var len = arr.length;
    for (var i = 0; i < len - 1; i++) {
        for (var j = 0; j < len - 1 - i; j++) {
            if (arr[j] > arr[j+1]) {        // 相邻元素两两对比
                var temp = arr[j+1];        // 元素交换
                arr[j+1] = arr[j];
                arr[j] = temp;
            }
        }
    }
    return arr;
}
```

> 区别在于第二种方法把第一个for循环作为循环次数，真正是第二个FOR循环来做判断。第一种方法不是相邻两项进行对比，而是一直交换某一项直到最后。



