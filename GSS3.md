*Problem: SPOJ - GSS3
*Tag: Graph - Segment Tree
== Content ==
You are given a sequence A of N (N <= 50000) integers between -10000 and 10000. On this sequence you have to apply M (M <= 50000) operations: <br />
modify the i-th element in the sequence or for given x y print max{Ai + Ai+1 + .. + Aj | x<=i<=j<=y }.<br />
==== Input: ====
The first line of input contains an integer N. The following line contains N integers, representing the sequence A1..AN. 
The third line contains an integer M. <br />
The next M lines contain the operations in following form:<br />
0 x y: modify Ax into y (|y|<=10000).<br />
1 x y: print max{Ai + Ai+1 + .. + Aj | x<=i<=j<=y }.<br /><br />
==== Output: ====
For each query, print an integer as the problem required.<br /><br />
==== Example: ====
Input:
 4
 1 2 3 4
 4
 1 1 3
 0 3 -3
 1 2 4
 1 3 3
Output:
 6
 4
 -3

== Solution: ==
(GSS1 + Update in Segment Tree)
For each segment [x..y] you need to know four integers:<br />
1) SUM — sum of all numbers in this segment <br />
2) BEST — maximal sum of any subsegment of this segment<br />
3) BestLeft maximal sum of any subsegment [i..j] of this segment, and i == x<br />
4) BestRight maximal sum of any subsegment [i..j] of this segment, and j == y<br />
if we know all these integers for two intervals [L..M] and [M+1..R] we can easy calculate them for interval [L..R].<br />

== Code: ==
    #include <bits/stdc++.h>
    #define maxn 50005
    #define maxx(a,b,c) max(a,max(b,c))
    #define maxa (long long) 1e18
    #define int long long
    #define mina -maxa
    using namespace std;
    struct Node
    {
        int l,r,ms,s;
    }st[4*maxn+5];
    Node operator + (Node a,Node b)
    {
        Node res;
        res.s = a.s + b.s;
        res.l = max(a.l,a.s+b.l);
        res.r = max(b.r,b.s+a.r);
        res.ms = maxx(a.ms,b.ms,a.r+b.l);
        return res;
    }
    int a[maxn],n,q;
    void make_st(int node,int l,int r)
    {
        if(l==r)
        {
            Node h = {a[l],a[l],a[l],a[l]};
            st[node] = h;
            return;
        }
        make_st(node*2,l,(l+r)/2);
        make_st(node*2+1,(l+r)/2+1,r);
        st[node] = st[node*2] + st[node*2+1];
    }
    void update (int node,int l,int r,int u,int val)
    {
        if(u<l||r<u)
            return;
        if(l==r)
        {
            st[node] = {val,val,val,val};
            return;
        }
        update(node*2,l,(l+r)/2,u,val);
        update(node*2+1,(l+r)/2+1,r,u,val);
        st[node] = st[node*2] + st[node*2+1];
    }
    Node get(int node,int l,int r,int u,int v)
    {
        if(v<l||r<u)
        {
            Node h = {mina,mina,mina,(long long)0};
            return h;
        }
        if(u<=l && r<=v)
            return st[node];
        Node a = get(node*2,l,(l+r)/2,u,v);
        Node b = get(node*2+1,(l+r)/2+1,r,u,v);
        return a + b;
    }
    main()
    {
        scanf("%lld",&n);
        for(int i=1;i<=n;i++)
            scanf("%lld",&a[i]);
        make_st(1,1,n);
        scanf("%lld",&q);
        while(q--)
        {
            int in,x,y;
            scanf("%lld%lld%lld",&in,&x,&y);
            if(in == 0)
                update(1,1,n,x,y);
            else
            {
                Node res = get(1,1,n,x,y);
                printf("%lld\n",res.ms);
            }
        }
    }
