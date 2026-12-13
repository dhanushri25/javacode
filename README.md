# 
import java.lang.System;
import java.util.Scanner;
class hello
{
    public static void main (String args[])
    {
     Scanner scan=new Scanner(System.in);
     
     String name=scan.nextLine();

     int age=scan.nextInt();
     scan.nextLine();
     String address=scan.nextLine();
     System.out.println ("my name is:"+name);
     System.out.println("my age is:"+age);
    System.out.println("my address is:"+address);

     

    }
}
—————————————————————————————————————


import java.lang.System;
import java.util.Scanner;
class hello
{
    public static void main (String args[])
    {
        Scanner scan=new Scanner(System.in);
        System.out.println("the name of student:" );
        String name=scan.nextLine();
        System.out.println("the score of student:" );
        double score=scan.nextDouble();
        scan.nextLine();
        System.out.println("the dept of student:" );
         
        String dept=scan.nextLine();
        System.out.println("the value is d: ");
        double d=score/10;
        System.out.println(d);

    }
}

—————————————————————————————————————

import java.lang.System;
import java.util.Scanner;
class hello
{
    public static void main (String args[])
    {
        Scanner scan=new Scanner(System.in);
        int[] num=new int[5];
        for( int i=0;i<=4;i=i+1)
        {
            num[i]=scan.nextInt();
        }
        for(int i=0;i<=4;i=i+1)
        {
            System.out.println(num[i]);
        }
        
        

    }
}

    

——————————————————————————————————————
For printing 2 table

import java.lang.System;
import java.util.Scanner;
class hello
{
    public static void main (String args[])
    {
        for(int i=1;i<=10;i=i+1)
        {
            System.out.println(i+"*3="+i*3);
        }
    }
}



    
—————————————————————————————————————
    
       
import java.lang.System;
import java.util.Scanner;
class hello
{
    public static void main (String args[])
    {
       for(int i=1;i<=1;i=i+1)
       {
        for(int j=1;j<=3;j=j+1)
        
        {
       System.out.println("* * *");
        }
       }
    }
}

—————————————————————————————————————    
    
    
    import java.lang.System;
import java.util.Scanner;
class hello
{
    public static void main (String args[])
    {
       for(int i=1;i<=3;i=i+1)
       {
        for(int j=1;j<=i; j=j+1)
        
        {
       System.out.print("*");
        }
        System.out.println();
       }
    }
}

    
——————————————————————————————————————    
    
    import java.lang.System;
import java.util.Scanner;
class hello
{
    public static void main (String args[])
    {
       for(int i=1;i<=3;i=i+1)
       {
        for(int j=1;j<=3;j=j+1)
        
        {
       System.out.print("*");
        }
        System.out.println();
       }
    }
}

 —————————————————————————————————————-   
    
    //import java.lang.System;
//import java.util.Scanner;
import java.util.Random;
class hello
{
    public static void main (String args[])
    {
       Random rand=new Random();
       int newnum=0;
       while (newnum!=5)
       {
        newnum=rand.nextInt(11);
       System.out.println(newnum);
       }


    }
}

    
    
    —————————————————————————————————————
    
       


import java.lang.System;
import java.util.Scanner;
class hello
{
    public static void main(String args[]) 
    {
        Scanner scan= new Scanner(System.in);
        int count=0;
       do{
        System.out.println("Enter the number>10");
        count=scan.nextInt();
       }while(count<=10);

    }
}
    
    
    
    
       

    
    
    
    
       

    
    
    
       
