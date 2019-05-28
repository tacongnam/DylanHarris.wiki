*Problem: VNSPOJ - AMSSEQ
*Tag: DP 
== Content ==
Cho 1 dãy số gồm N phần tử (N ≤ 10000), mỗi phần tử có 1 giá trị nằm trong khoảng [-1000, 1000]. Ban đầu, bạn sẽ ở vị trí ô số 0 với tổng điểm là 0. Mỗi nước đi, người chơi có thể di chuyển sang phải tối thiểu là 1 bước và tối đa là K bước (K ≤ 10) . Khi dừng lại ở 1 ô nào đó thì giá trị của ô đó sẽ được cộng vào tổng điểm. Bạn có thể dừng cuộc chơi bất cứ lúc nào. Hãy tìm cách chơi sao cho tổng điểm nhận được là nhiều nhất. <br /><br />
==== Input: ====
Dòng đầu tiên chứa 2 số N, K.<br />
Dòng thứ 2 chứa N số của dãy, mỗi số cách nhau 1 dấu cách. Mỗi số nằm trong khoảng [-1000, 1000]<br /><br />
==== Output: ====
Số điểm lớn nhất có thể đạt được.<br /><br />
==== Giới hạn: ====
N ≤ 10000.<br />
K ≤ 10.<br /><br />
==== Example: ====
Input:
 5 2
 -2 3 -6 -4 5
Output:
 4

== Solution: ==

== Code: ==
 #include <bits/stdc++.h>
 using namespace std;
 int main()
 {
     int F[10005],a,n,k,res=0;
     cin>>n>>k;
     for(int i=1;i<=n;i++)
     {
         cin>>a;
         F[i]=-1e8;
         for(int j=1;j<=k;j++)
              if(i-j>=0) F[i]=max(F[i],F[i-j]+a);
         res=max(res,F[i]);
     }
     cout<<res;
 }
