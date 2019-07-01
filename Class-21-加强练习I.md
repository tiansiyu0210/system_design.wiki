## Q1 Element deduplication/removal in an array.

>隔板题：
**基本思想**： 用两个变量，一个记录当前指针的位置（fast index）， 一个记录挡板的位置（slow index）
**性质1**： slow左边是处理好的元素，fast右边是未处理的元素， 之间是无用的元素。每次只要分析当前元素的性质是否要加入或者移动slow挡板就可以了；
**性质2**： 用快慢两个指针，同向而行，处理完毕后，return的结果中，每个integer/char的相对位置不变。


1.  Q1-1 给定一个排好的数组，消除里面重复的元素，对于重复只保留一个

slow fast both start from index 1;
if(A[slow-1] == A[fast]) ==> fast++;
if(A[slow-1] != A[fast]) ==> A[slow] = A[fast] and slow++ and fast++;  
slow左边就是结果


2.  Q1-2 最多保留两个

slow fast start from index 2;

if(A[slow -2] == A[fast])  ==> fast++;
if(A[slow -2] != A[fast]) ==>  A[slow-1] = A[fast], slow++, fast++;
return slow -1;


3. Q1-3 重复的元素一个都不保留；
```
int fast = 0;
int slow = 0;

while (fast < A.length){
  int begin = fast;
  while(fast < A.length && A[fast] == A[begin]){fast++;}
  if(fast - begin == 1){
    input[slow++] = input[begin];
  }
}

return slow; //slow must be equal to the final length of the result array;
```


