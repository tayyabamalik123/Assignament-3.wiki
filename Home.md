## iterface code


package AC;

interface AC {


    void dispAC();

}

interface AB{

    void dispAB();

}

class A implements AC,AB

{

    @Override

    public void dispAC(){

        System.out.println(" my website"); 

    }

    @Override

    
public void dispAB(){

System.out.println("method from AB");

}
}
class test{
  
    public static void main(String[] args) {

        A obj;

        obj=new A();

            obj.dispAC();


            obj.dispAB();

        }

}

## Qus# 2. interface



interface AB

{
void a();
  
void b();
  
void c(); 
 
void d();
  
}
 
  
abstract class B implements AB{

  
public void c(){System.out.println("my name c");}
  
}
    
class M extends B{

  
public void a(){System.out.println("my name");} 
 

public void b(){System.out.println("my class");}  


public void d(){System.out.println("my country");}  


}  
  
class Test{  

public static void main(String args[]){  

AB a=new M();  

a.a();  

a.b();  

a.c();  

a.d();  

}

} 


## QUS# 3 sbstract code


abstract class Bike{
  
   Bike(){System.out.println("bike is created");} 
 
   abstract void run(); 
 
   void changeGear(){System.out.println("gear changed");} 
 
 }
  
  
 class Honda extends Bike{ 
 
 void run(){System.out.println("running safely..");} 
 
 }  

 class TestAbstraction2{  


 public static void main(String args[]){
  
  Bike obj = new Honda();
  
  obj.run(); 
 
  obj.changeGear();
  
 } 
 
} 
