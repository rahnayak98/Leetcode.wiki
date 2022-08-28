My Submission:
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
    public ListNode middleNode(ListNode head) {
        ListNode temp=head;
        ListNode temp1=head;
        int counter=1;
        int counter2=0;
        while(temp.next!=null)
        {
            counter++;
            temp=temp.next;
        }
        System.out.println(counter);
        int mid=(counter/2);
        while(temp1.next!=null)
        {
            if(mid==counter2)
            {
                return temp1;
            }
            else
            {
                counter2++;
                temp1=temp1.next;
            }
        }
        return temp1;
        
        
    }
}

Better Solution:
class Solution {
    public ListNode middleNode(ListNode head) {
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }
}