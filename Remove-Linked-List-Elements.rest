/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    
    public static ListNode insert(ListNode head,int arrele)
    {
        ListNode newnode=new ListNode();
        newnode.val=arrele;
        newnode.next=head;
        head=newnode;
        return head;
    }
    public static ListNode arrtoll(ArrayList<Integer> arrli, int n)
    {
        ListNode head=null;
        for(int i=n-1;i>=0;i--)
        {
            head=insert(head,arrli.get(i));
        }
        return head;
    }
    
    public ListNode removeElements(ListNode head, int val) {
        ListNode temp=head;
        ArrayList<Integer> arr= new ArrayList();
                ArrayList<Integer> arr2= new ArrayList();

        while(temp!=null)
        {
            arr.add(temp.val);
            // if(temp.val==val)
            // {
            //     temp=temp.next.next;
            // }
            temp=temp.next;
        }
        for(int i=0;i<arr.size();i++)
        {
             if(arr.get(i)!=val)
             {
             arr2.add(arr.get(i));
            }
        }
        System.out.println(arr2);
        return arrtoll(arr2,arr2.size());
        
    }
}


# My Better Solution
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode removeElements(ListNode head, int val) {
        if(head==null)
            return head;
         while (head!= null && head.val == val){
            head = head.next;
        }
        ListNode temp=head;
        
        
        
        while(temp!= null && temp.next!=null)
        {            
            
              if(temp.next.val==val)
            {
                temp.next=temp.next.next;
            }

            
            else
                temp=temp.next;
            
            
        }
   
        
        
        
        return head;
        
    }
}