*Problem: AD - SUP2
*Tag: DP, [[#TAG Tăng tốc chương trình]]
== Content ==
Cho dãy số a1, a2, ..., an (1≤n≤10^6, |ai| <= 10^9). Hãy tìm dãy con của dãy số đã cho gồm các phần tử liên tiếp sao cho tổng các phần tử của dãy con này là lớn nhất.<br /><br />
==== Input: ====
Dòng 1: Số nguyên dương n <br />
Dòng 2: n số nguyên dương a1, a2, ..., an <br />
==== Output: ====
Dòng 1: In ra tổng lớn nhất của dãy con liên tiếp<br /><br />
==== Example: ====
Input:
 5
 3 2 -4 3 4
Output:
 8

== Solution: ==
Nếu bạn chưa làm bài [[AD SUP1]], vui lòng làm bài [[AD SUP1]]. <br />
Đối với bài toán này chúng ta thường sử dụng thuật toán O(n^2) để giải. Tuy nhiên do n <= 10^6 nên cách làm này không đem lại hiệu quả. Do đó, chúng ta sử dụng một thuật toán mới như sau: <br />
Dễ dàng thấy tổng từ i -> j là Sj - S(i-1) <=> Khi đó, ta gọi F[j] là tổng lớn nhất thoả mãn đề bài trong đoạn 1 -> j. Vì Sj cố định và Sj - S(i-1) đạt Max nên S(i-1) phải là min(S1 -> S(i-1)). Việc này rất dễ dàng để tìm được nếu ta sử dụng một biến MIN để lưu giá trị nhỏ nhất từ 1 -> (i-1). Độ phức tạp cho thuật toán mới này là O(n).
== Code: ==
 