class Solution {
    public void dfs(int sr,int sc,int[][] ans,int[][]image,int newcolor,int[] delrow,int[] delcol, int initcolor)
    {
        ans[sr][sc]=newcolor;
        int n=image.length;
        int m=image[0].length;
        for(int i=0;i<4;i++)
        {
            int nrow=sr+delrow[i];
            int ncol=sc+delcol[i];
            if(nrow>=0 && nrow<n && ncol>=0 && ncol<m && image[nrow][ncol]==initcolor 
                && ans[nrow][ncol]!=newcolor)
                {
                    dfs(nrow,ncol,ans,image,newcolor,delrow,delcol,initcolor);
                }

        }

    }
    public int[][] floodFill(int[][] image, int sr, int sc, int color) {
        int initcolor=image[sr][sc];
        int ans[][]= image;
        int delrow[]={-1,0,1,0};
        int delcol[]={0,1,0,-1};
        dfs(sr,sc,ans,image,color,delrow,delcol,initcolor);
        return ans;
    }
}