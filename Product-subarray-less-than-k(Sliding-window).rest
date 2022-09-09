class Solution {
    public int numSubarrayProductLessThanK(int[] nums, int k) {
        
        if(k<=1)
            return 0;
        
        int i=0,j=0,count=0;
       // ArrayList<Integer> set= new ArrayList<Integer>();
                    int prod=1;

        while(i<nums.length)
        {
            prod=prod*nums[i];
            
            while(prod>=k)
            {
               // set.remove(nums[j]);

                prod=prod/nums[j];
                               // System.out.println(prod);
                

                j++;
            }
            count+=(i-j+1);
          //  set.add(nums[i]);
            i++;
         }
        return count;
    }
}