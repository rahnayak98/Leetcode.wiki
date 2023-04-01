class Solution {
    public boolean isSubsequence(String s, String t) {
        int leftbound=s.length(),rightbound=t.length();

        int left=0,right=0;

        while(left<leftbound && right<rightbound)
        {
            if(s.charAt(left)==t.charAt(right))
            {
                left++;
            }
            right++;
        }
        return left==leftbound;
    }
}