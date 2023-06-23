## import java.util.*;
public class HelloWorld{

     public static void main(String []args){
        System.out.println("Sum the Digit");
        Scanner sc = new Scanner(System.in);
        int a = sc.nextInt();
        int ans = havePrint(a);
        System.out.print(ans);
        
     }
     
     public static int havePrint(int n){
         
         if(n == 0){
             return 0;
         }
         
         return n%10 + havePrint(n/10);
     }
}