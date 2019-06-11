*Problem: VNSPOJ - LIS
*Tag: DP, Binary Search
== Content ==
Giống bài [[LIQ]]  <br /><br />
==== Input: ====
Dòng 1 gồm 1 số nguyên là số N (1 ≤ N ≤ 30000).<br />
Dòng thứ 2 ghi N số nguyên A[1], A[2], .. A[N], các số trong phạm vi long int (int trong C++) .<br /><br />
==== Output: ====
Ghi ra độ dài của dãy con tăng đơn điệu dài nhất.<br /><br />
==== Example: ====
Input:
 5
 2 1 4 3 5
Output:
 3

== Solution: ==

== Code: ==
    #include <bits/stdc++.h>
    using namespace std;
    int n,a,res;
    vector<int> F;
    int main()
    {
        cin>>n;
        for(int i=1;i<=n;i++)
        {
            cin>>a;
            int l = lower_bound(F.begin(),F.end(),a) - F.begin();
            if(l == F.size())
                F.push_back(a);
            else
                F[l] = a;
        }
        cout<<F.size();
    }