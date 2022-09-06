# My Solution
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
    public int sumOfLeftLeaves(TreeNode root) {
        if(root==null)
            return 0;
        int sum=0;
        Stack<TreeNode> stak = new Stack();
        stak.add(root);
        while(!(stak.isEmpty()))
              {
                  TreeNode t=stak.pop();
                  if(t.left!=null)
                  {
                      if(t.left.left==null && t.left.right==null)
                      {
                          sum+=t.left.val;
                      }
                      else
                      {
                          stak.add(t.left);
                      }
                  }
                  
                     if(t.right!=null)
                     {
                         if(t.right.left!=null || t.right.right!=null)
                         {
                             stak.add(t.right);
                         }
                     }
                      
                  
              }
              
              return sum;
              
              
        
    }
}