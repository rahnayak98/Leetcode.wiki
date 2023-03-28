class Solution {
    public String minWindow(String s, String t) {

        if(s == null || s.length() < t.length() || s.length() == 0){
        return "";
    }
        int count=0;
        int start=0;
        int minlength=Integer.MAX_VALUE;
        int minleft=0;

        HashMap<Character,Integer> hmap= new HashMap<>();

        for(char c : t.toCharArray()){
        if(hmap.containsKey(c)){
            hmap.put(c,hmap.get(c)+1);
        }else{
            hmap.put(c,1);
        }
    }

       for(int i=0;i<s.length();i++)
       {
           if(hmap.containsKey(s.charAt(i)))
           {
               hmap.put(s.charAt(i),hmap.get(s.charAt(i))-1);
               if(hmap.get(s.charAt(i))>=0)
               {
                   count++;
               }
           }

           while(count==t.length())
           {
               if(minlength>i-start+1)
               {
                   minlength=i-start+1;
                   minleft=start;
               }
               if(hmap.containsKey(s.charAt(start)))
               {
                   hmap.put(s.charAt(start),hmap.get(s.charAt(start))+1);
                   if(hmap.get(s.charAt(start))>0)
                   {
                       count--;
                   }
               }



               start++;
           }

       }
       if(minlength>s.length()) return "";
       return s.substring(minleft,minleft+minlength);

    }
}