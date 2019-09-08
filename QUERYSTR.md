*Problem: SPOJ - QTREE
*Tag: Hash, Z, KMP
== Content ==
McFn interesed in string problem recently.He found a interesing function and he felt he could use this function to invent a new match algorithm.<br /><br />

For a string S [1 ... n] and 1 <= i <= n, define F (i) is the length of the longest common suffix of S and S [1 ... i].<br /> 
For example, for the string S [1 ... 11] = zaaxbaacbaa, then F (1) = 0, F (2) = 1, F (3) = 2 (note that S [1 ... 3] = zaa), F (4) = 0, ... ... F (10) = 1, F (11) = 11; <br />
For the string S [1 ... n], 1 <= i <= n, S [i ... n] is its suffix;<br /><br />
==== Input: ====
The first line is a integer T.the number of test cases<br />
for each test case<br />
The first line is a string S, composed of only lowercase letters,  len (s) is the length of s,  1 <= len (s) <= 1000000; <br />
Next line, a number N (1 <= N <= 100000), denote that the number of quiries; <br />
The next N lines, each line contains a number x (1 <= x <= len (s)).<br /><br />
==== Output: ====
For each x the output F (x);<br /><br />

==== Example: ====
Input:
 1
 zaaxbaacbaa
 11
 1
 2
 3
 4
 5
 6
 7
 8
 9
 10
 11
Output:
 0
 1
 2
 0
 0
 1
 3
 0
 0
 1
 11

== Solution: ==
Sử dụng thuật toán Hash (hoặc Z, KMP) <br /><br >
== Code: ==
[https://github.com/tacongnam/DylanHarris/blob/master/Wiki/QUERYSTR.cpp QUERYSTR.cpp] <br />