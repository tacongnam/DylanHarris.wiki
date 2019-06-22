*Problem: VNSPOJ - DHLOCO - DH15
*Tag: Matrix
== Content ==
Determine the shortest path between the specified vertices in the graph given in the data.<br /><br />
==== Input: ====
first line - one integer - number of test cases<br />
For each test case the numbers V, K (number of vertices, number of edges) are given,<br />
Then K lines follow, each containing the following numbers separated by a single space: <br />
ai, bi, ci<br />
It means that the graph being described contains an edge from ai to bi,<br />
with a weight of ci.<br />
Below the graph description a line containing a pair of integers A, B is present.<br />
The goal is to find the shortest path from vertex A to vertex B.<br />
All numbers in the input data are integers in the range 0..10000.<br /><br />
==== Output: ====
For each test case your program should output (in a separate line) a single number C - the length of the shortest path from vertex A to vertex B. In case there is no such path, your program should output a single word "NO" (without quotes)<br /><br />
==== Example: ====
Input:
 3
 3 2
 1 2 5
 2 3 7
 1 3
 3 3
 1 2 4
 1 3 7
 2 3 1
 1 3
 3 1
 1 2 4
 1 3
Output:
 12
 5
 NO
== Solution ==
Đây là một bài DIJKSTRA cơ bản
== Code ==
    #include <bits/stdc++.h>
    #define maxn 10005
    #define ii pair<int,int>
    using namespace std;
    int n,m,f,s,vi[maxn],d[maxn],t;
    vector<ii >g[maxn];
    void setup()
    {
        for(int i=0;i<=10004;i++)
            g[i].clear();
        memset(vi,0,sizeof(vi));
        memset(d,0,sizeof(d));
    }
    int main()
    {
        scanf("%d",&t);
        while(t--)
        {
            setup();
            priority_queue<ii,vector<ii >,greater<ii > > pq;
            scanf("%d%d",&n,&m);
            for(int i=1; i<=m; i++)
            {
                int u,v,w;
                scanf("%d%d%d",&u,&v,&w);
                g[u].push_back({v,w});
            }
            scanf("%d%d",&f,&s);
            for(int i=1; i<=n; i++)
                d[i] = INT_MAX;
            d[f] = 0;
            pq.push({0,f});
            while(!pq.empty())
            {
                ii u = pq.top();
                pq.pop();
                vi[u.second] = 1;
                for(int i=0; i<g[u.second].size(); i++)
                {
                    ii v = g[u.second][i];
                    if(vi[v.first])
                        continue;
                    d[v.first] = min(d[v.first],d[u.second]+v.second);
                    pq.push({d[v.first],v.first});
                }
            }
            if(d[s] != INT_MAX && d[f] != INT_MAX)
                printf("%d\n",d[s]-d[f]);
            else
                printf("NO\n");
        }
    }