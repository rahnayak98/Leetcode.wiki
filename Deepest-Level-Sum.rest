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
    public static void treeetraverse(TreeNode node,ArrayList<Integer> arrli)
    {
        if (node == null) {
      return;
    }

    Queue<TreeNode> q = new LinkedList<TreeNode>();
    q.add(node);

    while (true) {
      int size = q.size();
        
        int count=size;
        
      if (size == 0) {
        break;
      }
      int sum=0;
      while (size > 0) {
        TreeNode t = q.remove();
        sum = sum + t.val;
        
        if (t.left != null) {
          q.add(t.left);
        }

        if (t.right != null) {
          q.add(t.right);
        }

        size--;
      }
        arrli.add(sum);
        System.out.println(arrli);
        
        
        
    }
        return;
    }
    
    
    public int deepestLeavesSum(TreeNode root) {
        int i=0;
        ArrayList<Integer> arrli= new ArrayList<Integer>();
        treeetraverse(root,arrli);
                i=arrli.get(arrli.size()-1);

        return i;
    }
}