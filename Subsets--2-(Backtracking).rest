class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        List<List<Integer>> arrli= new ArrayList<>();
      //  List<List<Integer>> res= new ArrayList<>();
        Arrays.sort(nums);
        backtrack(0,new ArrayList<>(),arrli,nums);
        
        
        
        return arrli;
    }
    
      public static void backtrack(int index,ArrayList<Integer> arr,List<List<Integer>> arrli,int [] nums)
    {
        arrli.add(new ArrayList(arr));
          for(int i=index;i<nums.length;i++)
          {
              if(i>index && nums[i]==nums[i-1])
                  continue;
              arr.add(nums[i]);
              backtrack(i+1,arr,arrli,nums);
              arr.remove(arr.size()-1);
          }
        
        
    }
}