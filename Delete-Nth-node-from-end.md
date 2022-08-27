My Solution:

class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode temp=head;
        ListNode temp1=head;
        int k=1;
        int z=0;
        while(temp.next!=null)
        {
            k++;
            temp=temp.next;
        }
                System.out.println((k));

        if(k==1)
        {
            return null;
        }
        else if((k)==n)
        {
             temp1=temp1.next;
            // return temp1;
                      //  System.out.println((k-1));
            return temp1;

        }
        else
        {
            System.out.println((k-z-1)==n);
            while(temp1.next!=null)
            {
                            System.out.println((k-z)==n);

                if((k-z-1)==n)
                {
                    temp1.next=temp1.next.next;
                    return head;
                }
                else
                {
                    z++;
                    temp1=temp1.next;
                }
            }
            return null;
        
        }
        
    }
}



Better Solution:
public ListNode removeNthFromEnd(ListNode head, int n) {
        int count = 0; // creating a counter variable to get the number of Nodes
        
        ListNode list = head;  // here creating a Node that will point to the head Node, so the list is now pointing to the head Node
        
        while(list != null) {    // as list is pointing to head Node and I wanna reach to the end Node, 
                                // I will run a loop starting from head Node until the end of the list i.e. until the list becomes null
            
            list = list.next;   // this statement will make "list" point to the next Node ( like in i++, if i is 1 then it will become 2 )
                                // before list ---> head..... now list ---> head.next ( for easy understanding )
            count++;            // as we'll go forward, we'll keep on increasing our counter variable to know the size of the list
        }
        
        int node = count - n;   // this is position of required Node from the start 
                                // if list.size() == 9 and we need to delete 2nd element from end
                                // node = 9 (size) - 2 (end position)  == 7 (position from start)
        
        if( node == 0) {        // suppose in above example position from end is 9
                                // means position from start ==> 9-9 = 0
                                // we have to delete the first element that is head so we'll simply return head.next 
                                
            return head.next;   // list that will pass the whole list except head because we wanna delete it so head.next 
                                // as mentioned earlier head.next will point to second Node head here

        }
        list = head;            // now if you remember, we have iterated through this list pointer to know the size, so it will be pointing to the 
                                // last Node, in this statement I made sure that it again will point to the head Node ( Now you can understand why 
                                // we created a seperate Node "list" and not used the head Node in the argument
        
        while(node-- > 1) {     // here I'm simply running a loop till node becomes less than 1 (not 0 because we need to go the Node before the 
                                // Node we wanna delete ( like if we wanna delete 7th Node so we'll go to Node 6 ) you'll see why
            list = list.next;   // now the list Node will point to the 6th Node if we wanna delete 7th, after this loop completes
        }
        list.next = list.next.next;     // simply understand it by the notations below
                                        // current situation :-  list ----> Node (6th)
                                        //                       list.next = 7th Node
                                        //                       list.next.next = 8th Node ( null if not present )
                                        //  so here's the basic logic  :- if we wanna remove 7th Node we'll just cut it's link from 6th Node 
                                        //  and we'll make our 8th Node as 7th by pointing 6th Node's next to the 8th Node so 6th ----> 8th 
                                        
        return head;                    // we can't return "list" for reasons explained earlier beacaue currently list is pointing to 6th Node
                                        // and we have to return the starting Node so we'll return head Node
                                        // if you're wondering how? then let me make this also clear that "list" is not a copy of head, it's just pointing 
                                        // to head Node, so the changes made will also reflect in the head Node
                                        // I hope I explained everything, so Please Upvote if you haven't already
    }