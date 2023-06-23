




import java.util.*;
public class HelloWorld{

     public static void main(String []args){
        System.out.println("Finding the factorial");
        Scanner sc = new Scanner(System.in);
        int a = sc.nextInt();
        int ans = havePrint(a);
        System.out.print(ans);
        
     }
     
     public static int havePrint(int n){
         
         
         if(n == 1){
             return 1;
         }
         
         return n * havePrint(n-1);
     }
}