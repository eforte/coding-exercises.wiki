### What will happen if an invalid type of object is put in a collection of another type ?
javac will try to convert the object type into the list type. If the conversion is not possible the compilation will fail. The compiler output would show:  
**error: incompatible types: description of the conversion failure goes here**

    import java.util.*;
    class Main {
      public static void main(String[] args) {
        List<Integer> l = new ArrayList<Integer>();
        l.add(new Integer("1"));
        l.add(new Integer("2"));
        String str = "an string";
        System.out.println(Arrays.toString(l.toArray()));
        l.add(str);                
        System.out.println(Arrays.toString(l.toArray()));
      }
    }

In the CLI:

    javac -classpath .:/run_dir/junit-4.12.jar:target/dependency/* -d . Main.java
    Main.java:10: error: incompatible types: String cannot be converted to Integer
        l.add(str);                
              ^
    Note: Main.java uses or overrides a deprecated API.
    Note: Recompile with -Xlint:deprecation for details.
    Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output
    1 error
    compiler exit status 1
 
