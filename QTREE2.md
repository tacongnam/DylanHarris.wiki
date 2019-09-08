*Problem: SPOJ - QTREE2
*Tag: LCA
== Content ==
You are given a tree (an undirected acyclic connected graph) with N nodes, and edges numbered 1, 2, 3...N-1. Each edge has an integer value assigned to it, representing its length.<br /><br />

We will ask you to perfrom some instructions of the following form:<br /><br />

DIST a b : ask for the distance between node a and node b<br />
or<br />
KTH a b k : ask for the k-th node on the path from node a to node b<br /><br />
==== Input: ====
The first line of input contains an integer t, the number of test cases (t <= 25). t test cases follow.<br />
<br />
For each test case:<br />
<br />
In the first line there is an integer N (N <= 10000)<br />
In the next N-1 lines, the i-th line describes the i-th edge: a line with three integers a b c denotes an edge between a, b of cost c (c <= 100000)<br />
The next lines contain instructions "DIST a b" or "KTH a b k"<br />
The end of each test case is signified by the string "DONE".<br />
There is one blank line between successive tests.<br /><br />
==== Output: ====
For each "DIST" or "KTH" operation, write one integer representing its result.<br />

Print one blank line after each test.<br /><br />

==== Example: ====
Input:
 1
 6
 1 2 1
 2 4 1
 2 5 2
 1 3 1
 3 6 2
 DIST 4 6
 KTH 4 6 4
 DONE
Output:
 5
 3

== Solution: ==
Sử dụng thuật toán LCA <br /><br >
== Code: ==
[https://github.com/tacongnam/DylanHarris/blob/master/Wiki/QTREE2.cpp QTREE2.cpp] <br />