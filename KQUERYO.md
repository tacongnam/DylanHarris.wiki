*Problem: SPOJ - KQUERYO
*Tag: Segment Tree, Binary Search
== Content ==
Given a sequence of n numbers a1, a2, ..., an and a number of k-queries. A k-query is a triple (i, j, k) (1 ≤ i ≤ j ≤ n). For each k-query (i, j, k), you have to return the number of elements greater than k in the subsequence ai, ai+1, ..., aj.<br /><br />
==== Input: ====
Line 1: n (1 ≤ n ≤ 30000).<br />
Line 2: n numbers a1, a2, ..., an (1 ≤ ai ≤ 10^9).<br />
Line 3: q (1 ≤ q ≤ 200000), the number of k- queries.<br />
In the next q lines, each line contains 3 numbers a, b, c representing a k-query. You should do the following:<br />
i = a xor last_ans<br />
j = b xor last_ans<br />
k = c xor last_ans<br />
After that 1 ≤ i ≤ j ≤ n, 1 ≤ k ≤ 109 holds.<br />
Where last_ans = the answer to the last query (for the first query it's 0).<br /><br />
==== Output: ====
For each k-query (i, j, k), print the number of elements greater than k in the subsequence ai, ai+1, ..., aj in a single line.<br /><br />

==== Example: ====
Input:
 6
 8 9 3 5 1 9
 5
 2 3 5
 3 3 7
 0 0 11
 0 0 2
 3 7 4
Output:
 1
 1
 0
 0
 2

== Solution: ==
Bản Offline [[KQUERY]] <br />
Sử dụng Segment Tree để lưu thông tin, trên mỗi nút là 1 vector lưu tất cả các giá trị mà nó đang quản lý <br /><br />
== Code: ==
[https://github.com/tacongnam/DylanHarris/blob/master/Wiki/KQUERYO.cpp KQUERYO.cpp] <br />