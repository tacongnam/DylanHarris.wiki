*Problem: SPOJ - POSTERS
*Tag: Map - Segment Tree, Binary Search
== Content: ==
A parliamentary election was being held in Byteland. Its enterprising and orderly citizens decided to limit the entire election campaign to a single dedicated wall, so as not to ruin the panorama with countless posters and billboards. Every politician was allowed to hang exactly one poster on the wall. All posters extend from top to bottom, but are hung at different points of the wall, and may be of different width. The wall is divided horizontally into sections, and a poster completely occupies two or more adjacent sections.<br />
With time, some of the posters were covered (partially or completely) by those of other politicians. Knowing the location of all the posters and the order in which they were hung, determine how many posters have at least one visible section in the end.<br />

==== Dữ liệu ====
The input begins with the integer t, the number of test cases. Then t test cases follow.<br />
Each test case begins with a line containing integer n - the number of posters (1 <= n <= 40000). Then n lines follow, the i-th (1 <= i <= n) containing exactly two integers li ri, denoting the numbers of the leftmost and rightmost sections covered by the i-th poster (1 <= li < ri <= 107). The input order corresponds to the order of hanging posters.<br />

==== Kết quả ====
For each test case output a line containing one integer - the number of posters with visible sections.t<br /><br />
==== Ví dụ ====
Input:
 1
 5
 1 4
 2 6
 8 10
 3 4
 7 10 
Output:
 4

== Solution ==
Sử dụng Segment Tree, mỗi nút [l,r] sẽ lưu chỉ số của biển quảng cáo phủ trên toàn bộ đoạn [l,r] <br />
P/s: Do có 10^7 ô nên cần sử dụng map để lưu thông tin cây
== Code ==
    #include <bits/stdc++.h>
    #define maxn 400005
    #define maxu 10000000
    using namespace std;
    map<int,int> st;
    int n,t,id,check[maxn],res;
    void down(int node)
    {
        st[node*2] = st[node*2+1] = st[node];
        st[node] = -1;
    }
    void update(int node,int l,int r,int u,int v)
    {
        if(r<u||v<l)
            return;
        if(u<=l&&r<=v)
        {
            st[node] = id;
            return;
        }
        if(st[node] > 0)
            down(node);
        update(node*2,l,(l+r)/2,u,v);
        update(node*2+1,(l+r)/2+1,r,u,v);
        if(st[node*2] != 0 || st[node*2+1] != 0)
            st[node] = -1;
    }
    void get(int node,int l,int r)
    {
        if(st[node] == 0 || check[st[node]] == 1)
            return;
        if(st[node] == -1 && l != r)
        {
            get(node*2,l,(l+r)/2);
            get(node*2+1,(l+r)/2+1,r);
        }
        if(st[node] > 0)
        {
            res++, check[st[node]] = 1;
            return;
        }
    }
    void setup()
    {
        id = 0, res = 0;
        memset(check,0,sizeof(check));
        st.clear();
    }
    main()
    {
        scanf("%d",&t);
        while(t--)
        {
            setup();
            scanf("%d",&n);
            for(int i=1;i<=n;i++)
            {
                id++;
                int u,v;
                scanf("%d%d",&u,&v);
                update(1,1,maxu,u,v);
            }
            get(1,1,maxu);
            printf("%d\n",res);
        }
    }