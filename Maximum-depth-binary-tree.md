/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public static void printpaths(TreeNode node,ArrayList<Integer> arrli)
    {
        int path[]= new int[10000];
        printpathrecur(node,path,0,arrli);
    }
    public static void printpathrecur(TreeNode node,int path[],int pathlen, ArrayList<Integer>arrli)
    {
        if(node==null)
            return;
        
        path[pathlen]=node.val;
        pathlen++;
        
        if(node.left==null && node.right==null)
        {
            printsumpath(path,pathlen,arrli);
        }
        else
        {
            printpathrecur(node.left,path,pathlen,arrli);
             printpathrecur(node.right,path,pathlen,arrli);
        }
    }
     public static void printsumpath(int ints[],int j,ArrayList<Integer>arrli)
     {
         arrli.add(j);
     }
    
    
    public int maxDepth(TreeNode root) {
        if(root==null)
        {
            return 0;
        }
        else{
        
        
        ArrayList<Integer>aList= new ArrayList<Integer>();
        
        int x=0;
        printpaths(root,aList);
        Collections.sort(aList);
        System.out.println(aList);
        x=aList.get(aList.size()-1);
        
        return x;
        }
    }
}