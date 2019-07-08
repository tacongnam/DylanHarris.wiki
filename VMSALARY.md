*Problem: VNSPOJ - VMSALARY
*Tag: BIT
== Content ==
Tại công ty VM15, có N nhân viên được đánh số từ 1. Trong công ty, trừ CEO (nhân viên số 1), nhân viên thứ i luôn có cấp trên trực tiếp là nhân viên thứ  j với j < i. Nói cách khác, quan hệ giữa các nhân viên tạo thành một cấu trúc hình cây. <br />
(Cây là đồ thị vô hướng liên thông không có chu trình).<br />
Nếu nhân viên x là cấp trên trực tiếp của nhân viên y và nhân viên y là cấp trên của nhân viên z thì x là cấp trên (nhưng không trực tiếp) của nhân viên z.<br />
Nhân viên thứ i có mức lương là Ci. Hãy đếm số bộ ba nhân viên (x, y, z) khác nhau sao cho :<br />
Nhân viên thứ x là cấp trên của nhân viên thứ y và thứ z (không cần là cấp trên trực tiếp).
Lương của nhân viên thứ x cao hơn lương của nhân viên thứ y và thứ z.<br />
Bộ ba (x, y, z) được coi là giống với bộ ba (x, z, y).<br />
==== Input: ====
Dòng 1: chứa số nguyên dương N thể hiện số nhân viên.<br />
Dòng 2: chứa một số nguyên dương C1 thể hiện tiền lương của CEO (nhân viên 1).<br />
N-1 dòng tiếp theo: dòng thứ i chứa 2 số nguyên dương Pi+1 và Ci+1 lần lượt thể hiện cấp trên trực tiếp và tiền lương của nhân viên thứ i+1.<br />
==== Output: ====
Một số nguyên duy nhất là số lượng bộ ba thỏa mãn.<br />
Kết quả có thể vượt quá giới hạn số nguyên 32 bit.<br />
==== Giới hạn: ====
1 ≤ N ≤ 10^5.<br />
1 ≤ Ci ≤ 10^9.<br />
20% số test, N ≤ 100.<br />
15% số test, N ≤ 10^5, nhân viên thứ x là cấp trên của nhân viên thứ x+1, với 1 ≤ x < N.<br />
65% số test, N ≤ 10^5.<br />
==== Example: ====
Input:
 5
 3
 1 2
 1 2
 3 2
 3 1
Output:
 6

== Solution: ==

== Code: ==
[https://github.com/tacongnam/DylanHarris/blob/master/Wiki/VMSALARY.cpp VMSALARY.cpp] <br />