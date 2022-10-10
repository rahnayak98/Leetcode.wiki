class Solution {
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        List<List<Integer>> arr= new ArrayList();
        Arrays.sort(candidates);
        backtrack(0,candidates,arr,new ArrayList<Integer>(),target);
        return arr;
    }
    
    public static void backtrack(int start,int nums[],List<List<Integer>> arr,ArrayList<Integer> arrli,int target)
    {
        if(target==0)
        {
            arr.add(new ArrayList(arrli));
            return;
        }
        if(target<0)
            return;
        
        for(int i=start;i<nums.length;i++)
        {
            if(i>start && nums[i]==nums[i-1])
                continue;
            
            arrli.add(nums[i]);
            backtrack(i+1,nums,arr,arrli,target-nums[i]);
            arrli.remove(arrli.size()-1);
        }
        
        
    }
}