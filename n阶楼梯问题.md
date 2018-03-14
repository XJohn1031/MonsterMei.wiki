### 问题：楼梯有n阶，上楼梯可以一步1阶，2阶，3阶。求一共有多少走法。
编程思路：在楼梯n=1阶时，有f(1)=1;在楼梯有n=2阶时，有f(2)=2;在楼梯有n=3阶时，有f(3)=4.所以对于f(n),如果最后一步走了1阶，则f(n)=f(n-1),如果最后一步走了2阶，则f(n)=f(n-2),如果最后一步走了3步，则f(n)=f(n-3)。综上，对于n>3,f(n)=f(n-1)+f(n-2)+f(n-3)
java实现：
>     public class Nstep {
>         public int find(int n){
>             if(n<=0)return -1;
>             else if(n==1)return 1;
>             else if(n==2)return 2;
>             else if(n==3)return 4;
>             else return find(n-1)+find(n-2)+find(n-3);
>         }
>     
>         public static void main(String[] args) {
>             Nstep nstep = new Nstep();
>             System.out.println(nstep.find(1));
>         }
>     }
