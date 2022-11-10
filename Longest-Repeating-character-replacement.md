class Solution {
    public int characterReplacement(String s, int k) {
        char arr[]=s.toCharArray();
        
        HashMap<Character,Integer> hmap= new HashMap<>();
        
        int maxlen=0,l=0,r=0,mostfreq=0,n=s.length();
        
        
        while(r<n)
        {
            hmap.put(arr[r],hmap.getOrDefault(arr[r],0)+1);
            mostfreq=Math.max(mostfreq,hmap.get(arr[r]));
            
            if((r-l+1)-mostfreq>k)
            {
                hmap.put(arr[l],hmap.get(arr[l])-1);
                l++;
            }
            maxlen=Math.max(maxlen,(r-l+1));
            r++;
        }
        
        return maxlen;
    }
}