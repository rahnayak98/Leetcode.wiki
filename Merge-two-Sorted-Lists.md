# My Solution



class Solution {
    public ListNode insert(ListNode head, int arrayElement) 
{ 
    ListNode newNode = new ListNode(); 
    newNode.val = arrayElement; 
    newNode.next = head; 
    head = newNode; 
    return head; 
} 
    
public ListNode arrayToLinkedList(ArrayList<Integer> arrli, int n) 
{ 
    ListNode head = null; 
    for (int i = n - 1; i >= 0 ; i--) 
        head = insert(head, arrli.get(i)); 
    return head; 
}    
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
     
        ArrayList<Integer> arrli = new ArrayList<Integer>();
        LinkedList<Integer> ll = new LinkedList<Integer>();
        ListNode temp=list1;
        ListNode tem=list2;
        ListNode head=new ListNode();
        
            
        while(temp!=null)
        {
            arrli.add(temp.val);
            temp=temp.next;
            
        }
        
        
         while(tem!=null)
        {
            arrli.add(tem.val);
            tem=tem.next;
            
        }
        
        Collections.sort(arrli);
       return arrayToLinkedList(arrli,arrli.size());
}
}