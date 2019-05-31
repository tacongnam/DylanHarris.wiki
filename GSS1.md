#include <bits/stdc++.h>
#define maxn
#define maxx(a,b,c) max(a,max(b,c))
using namespace std;
struct Node
{
    int l,r,s;

    make_Node(int left,int right,int sum)
    {
        l = left, r = right, s = sum;
    }
};
bool operator + (Node a,Node b)
{
    Node res;
    res.l = max(a.l,a.s+b.l);
    res.r = max(b.r,b.s+a.r);
    res.s = a.s + b.s;
    return res;
}
void make_st(int node,int l,int r)
{
    if(l==r)
    {
        st[node].make_Node(a[l],a[l],a[l]);
        return;
    }
    make_st(node*2,l,(l+r)/2);
    make_st(node*2+1,(l+r)/2+1,r);
    st[node] = st[node*2] + st[node*2+1];
}
Node get(int node,int l,int r,int u,int v)
{
    if(u<l||r<u)
        return {0,0,0};
    if(u<=l && r<=v)
        return st[node];
    Node a = get(node*2,l,(l+r)/2,u,v);
    Node b = get(node*2+1,(l+r)/2+1,r,u,v);
    return a + b;
}
int main()
{
    scanf("%d%q",&n,&q);
    for(int i=1;i<=n;i++)
        scanf("%d",&a[i]),s[i] = s[i-1]+a[i];
    make_st(1,1,n);
    while(q--)
    {
        scanf("%d%d%d",&in,&x,&y);

    }
}
