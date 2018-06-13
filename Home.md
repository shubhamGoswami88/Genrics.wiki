overridden method of the subclass can declare/throw narrower (subclass of) checked exception (As shown in Program), o

import java.io.FileNotFoundException;

import java.io.IOException;
 
class SuperClass{
    void method() throws IOException{
           System.out.println("superClass method");
    }
}
 
class SubClass extends SuperClass{
    void method() throws FileNotFoundException{
           System.out.println("SubClass method");
    }
}


========================================================================================================================

 
 
overridden method of subclass cannot declare/throw broader (superclass of) checked exception (As shown in Program),




