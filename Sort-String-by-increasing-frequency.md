class Solution {
    public String frequencySort(String s) {
        HashMap<Character,Integer> hmap = new HashMap<>();

        for(char c:s.toCharArray())
        {
            hmap.put(c,hmap.getOrDefault(c,0)+1);

        }

        PriorityQueue<Character> maxheap= 
        new PriorityQueue<>((a,b)->hmap.get(b)-hmap.get(a));

        maxheap.addAll(hmap.keySet());
        StringBuilder  res= new StringBuilder();
        while(!maxheap.isEmpty())
        {
           char curr=maxheap.remove();
           for(int i=0;i<hmap.get(curr);i++)
           {
               res.append(curr);

           }

        }
        return res.toString();

    }
}