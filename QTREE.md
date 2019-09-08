*Problem: SPOJ - QTREE
*Tag: HLD
== Content ==
You are given a tree (an acyclic undirected connected graph) with N nodes, and edges numbered 1, 2, 3...N-1.<br /><br />

We will ask you to perfrom some instructions of the following form:<br /><br />

CHANGE i ti : change the cost of the i-th edge to ti<br />
or
QUERY a b : ask for the maximum edge cost on the path from node a to node b<br /><br />
==== Input: ====
The first line of input contains an integer t, the number of test cases (t <= 20). t test cases follow.

For each test case:
<br /><br />
In the first line there is an integer N (N <= 10000),<br />
In the next N-1 lines, the i-th line describes the i-th edge: a line with three integers a b c denotes an edge between a, b of cost c (c <= 1000000),<br />
The next lines contain instructions "CHANGE i ti" or "QUERY a b",<br />
The end of each test case is signified by the string "DONE".<br /><br />
==== Output: ====
For each "QUERY" operation, write one integer representing its result.<br /><br />

==== Example: ====
Input:
 1
 3
 1 2 1
 2 3 2
 QUERY 1 2
 CHANGE 1 3
 QUERY 1 2  
 DONE
Output:
 1
 3

== Solution: ==
Sử dụng thuật toán HLD <br /><br >
== Code: ==
[https://github.com/tacongnam/DylanHarris/blob/master/Wiki/QTREE.cpp QTREE.cpp] <br />