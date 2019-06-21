*Problem: VNSPOJ - LATGACH
*Tag: DP, Bignum, String
== Content ==
Cho một hình chữ nhật kích thước 2xN (1<=N<=100). Hãy đếm số cách lát các viên gạch nhỏ kích thước 1x2 và 2x1 vào hình trên sao cho không có phần nào của các viên gạch nhỏ thừa ra ngoài, cũng không có vùng diện tích nào của hình chữ nhật không được lát.
==== Input: ====
Gồm nhiều test, dòng đầu ghi số lượng test T ( T<=100 ). T dòng sau mỗi dòng ghi một số N.
==== Output: ====
Ghi ra T dòng là số cách lát tương ứng.
==== Example: ====
Input:
 3
 1
 2
 3
Output:
 1
 2
 3
== Solution: ==
Gọi số cách lát hình chữ nhật 2 x n là F[n]. <br />
Ta thấy rằng, từ HCN 2 x (n-1), ta có 1 cách để tạo thành HCN 2 x n. Từ HCN 2 x (n-2), ta có 1 cách để tạo thành HCN 2 x n (không tính cách xếp 2 HCN 2 x 1 vì nó sẽ tạo thành HCN 2 x (n-1) trước tiên). <br />
Do đó: F[n] = F[n-1] + F[n-2] với F[0] = 0, F[1] = 1 (Dãy số Fibonacci). <br />
Tuy nhiên, ta cần sử dụng kỹ thuật xử lý số lớn để tính vì số Fibonacci càng ngày càng lớn nhanh và không dùng phép lấy phần dư.
== Code: ==
    #include <bits/stdc++.h>
    #define ll long long
    using namespace std;
    string cong(string a,string b)
    {
        string res;
        int a1=a.size(),b1=b.size(),tong,nho=0;
        if(a1<b1) a.insert(0,b1-a1,'0');
        else b.insert(0,a1-b1,'0');
        for(int i=a.size()-1;i>=0;i--)
        {
            tong=(a[i]-48)+(b[i]-48)+nho;
            nho=tong/10;
            tong=tong%10;
            res.insert(0,1,char(tong+48));
        }
        if(nho>0) res.insert(0,1,char(nho+48));
        return res;
    }
    int main()
    {
        string a[105];
        a[0]="1"; a[1]="1";
        for(int i=2;i<=100;i++)
            a[i]=cong(a[i-1],a[i-2]);
        int T,b;
        cin>>T;
        for(int i=0;i<T;i++)
        {
            cin>>b;
            cout<<a[b]<<endl;
        }
    }
