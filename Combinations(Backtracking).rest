class Solution {
    
  
    
    public List<List<Integer>> combine(int n, int k) {
        int nums[]= new int[n];
        List<List<Integer>> arr= new ArrayList<List<Integer>>();
        for(int i=0;i<n;i++)
        {
            nums[i]=i+1;
        }
        
        
        backtrack(1,n,new ArrayList(), arr,k);
        
        
        
        return arr;
    }
    
    public static void backtrack(int start,int n,List<Integer> arrli,List<List<Integer>> arr,int k)
    {
if(arrli.size()==k)
{
    arr.add(new ArrayList(arrli));
    return;
}
        
        for(int i=start;i<=n;i++)
        {
            
            arrli.add(i);
            backtrack(i+1,n,arrli,arr,k);
                arrli.remove(arrli.size()-1);
            
        }
        
    }
}