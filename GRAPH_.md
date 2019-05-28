*Problem: VNSPOJ - GRAPH_
*Tag: Graph - Critical Edge - Node
== Content ==
Xét đơn đồ thị vô hướng G = (V, E) có n(1<=n<=10000) đỉnh và m(1<=m<=50000) cạnh. Người ta định nghĩa một đỉnh gọi là khớp nếu như xoá đỉnh đó sẽ làm tăng số thành phần liên thông của đồ thị. Tương tự như vậy, một cạnh được gọi là cầu nếu xoá cạnh đó sẽ làm tăng số thành phần liên thông của đồ thị. <br />
Vấn đề đặt ra là cần phải đếm tất cả các khớp và cầu của đồ thị G.<br /><br />
==== Input: ====
Dòng đầu: chứa hai số tự nhiên n,m. <br />
M dòng sau mỗi dòng chứa một cặp số (u,v) (u<>v, 1<=u<=n, 1<=v<n) mô tả một cạnh của G.<br /><br />
==== Output: ====
Gồm một dòng duy nhất ghi hai số, số thứ nhất là số khớp, số thứ hai là số cầu của G<br /><br />
==== Giới hạn: ====
1 <= n <= 10000<br />
|ai| <= 1000 <br />
1 <= m <= 100000 <br /><br />
==== Example: ====
Input:
 10 12
 1 10
 10 2
 10 3
 2 4
 4 5
 5 2
 3 6
 6 7
 7 3
 7 8
 8 9
 9 7
Output:
 4 3

== Solution: ==

== Code: ==
 #include <bits/stdc++.h>
 #define N 100005
 using namespace std;
 int n, m;
 vector<int> a[N];
 int CriticalEdge=0;
 bool CriticalNode[N];
 int Num[N], Low[N], cnt;
 void visit(int u, int p) {
      int NumChild = 0;
      Low[u] = Num[u] = ++cnt;
      for (int i=0; i<a[u].size(); i++)
      {   
          int v = a[u][i];
          if (v!=p) 
          {
             if (Num[v]!=0)
                Low[u] = min(Low[u], Num[v]);
             else 
             {
                 visit(v, u);
                 NumChild++;
                 Low[u] = min(Low[u], Low[v]);
                 if (Low[v] >= Num[v]) 
                     CriticalEdge++;
                 if (u==p && NumChild >= 2) 
                     CriticalNode[u] = true;
                 else if (Low[v] >= Num[u]) 
                     CriticalNode[u] = true;
             }
         }
     }
 }
 main() {
     scanf("%d%d", &n, &m);
     for (int i=1; i<=m; i++) {
         int x, y;
         scanf("%d%d", &x, &y);
         a[x].push_back(y);
         a[y].push_back(x);
     }
     for (int i=1; i<=n; i++)
         a[i].push_back(0);
     for (int i=1; i<=n; i++)
         if (!Num[i]) visit(i, i);
     
     int Count = 0;
     for (int i=1; i<=n; i++)
         if (CriticalNode[i]) Count++;
     printf("%d %d\n", Count, CriticalEdge);
 }