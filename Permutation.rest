class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> arr= new ArrayList<List<Integer>>();
        backtrack(arr,new ArrayList(),nums);
        return arr;
        
    }
    private static void backtrack(List<List<Integer>> arr,ArrayList<Integer> arrli,int[] nums)
    {
        if(arrli.size()==nums.length)
        {
            arr.add(new ArrayList<>(arrli));
                return;
        }
        
        for(int num:nums)
        {
            if(arrli.contains(num))
                continue;
            arrli.add(num);
            
            backtrack(arr,arrli,nums);
            
            arrli.remove(arrli.size()-1);
        }
        
    }
}