class Solution {
    public int twoSumLessThanK(int[] nums, int k) {
        Arrays.sort(nums);
        int leftptr=0,rightptr=nums.length-1;
        ArrayList<Integer> arrli= new ArrayList<>();
        int max=0;
        while(leftptr<rightptr)
        {
            if(nums[leftptr]+nums[rightptr]<k)
            {
               
                max=Math.max(max,nums[leftptr]+nums[rightptr]);
        leftptr++;

            }
            else
            rightptr--;
           
        }
        //return max;

        if(max>0)
        return max;
        else
        return -1;
    }
}