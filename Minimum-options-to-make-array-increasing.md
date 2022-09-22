# My solution 
int res=0;
        
        for(int i=0;i<nums.length-1;i++)
        {
            if(nums[i]>=nums[i+1])
            {
              nums[i+1]++;
                res++;
               // System.out.println(nums[i+1]);
                return res+=minOperations(nums);
                }
            else
                continue;
           
            
    
        }
        return res;

#better solution
class Solution {
    public int minOperations(int[] nums) {
        if (nums.length <= 1) {
            return 0;
        }

        int count = 0;
        int num = nums[0];
        for (int i = 1; i < nums.length; i++) {
            if (num == nums[i]) {
                count++;
                num++;
            } else if (num > nums[i]) {
                num++;
                count += num - nums[i];
            } else {
                num = nums[i];
            }
        }
        
        return count;
    }
}