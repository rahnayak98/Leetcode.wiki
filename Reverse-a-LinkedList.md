# My Solution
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
    public ListNode reverseList(ListNode head) {
    
        if(head==null)
        {
         return null;   
        } 
        else
        {
            ListNode prev=null;
        ListNode curr=head;
        ListNode temp=head.next;
        
        
        while(temp!=null)
        {
            
           // prev.next=curr;
            curr.next=prev;
            prev=curr;
            curr=temp;
            temp=temp.next;
        }
        curr.next=prev;
        return curr;
        }
    }
}

# Better Solution

