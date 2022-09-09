class Solution {
    public static boolean isunique(String s)
    {
        char arr[]=s.toCharArray();
        Arrays.sort(arr);
        for(int i=0;i<arr.length-1;i++)
        {
            if(arr[i]==arr[i+1])
                return false;
        }
        return true;
    }
    
    public int countGoodSubstrings(String s) {
        if(s.length()==0 || s==null || s.length()==2)
            return 0;
       int count=0;
        
        for(int i=0;i<s.length()-2;i++)
        {
            String k= s.substring(i,i+3);
            if(isunique(k))
                count++;
        }
        return count;
        
    }
}