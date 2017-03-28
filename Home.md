1. Why is Java called the “Platform Independent Programming Language”?
  Ans. Because java have translate code tool that is JVM, it can trans te code to let other system can understand the code.

2. What is the difference between JDK and JRE?
  Ans. JRE is used for running java programs, but JDK is used for create java programs.

3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”? 
  Ans. Primitive data types are type of variable in program such as boolean, int and double.
       Autoboxing is creating variables that is auto change their type.
       Unboxing is to convert it from a wrapper instance of such primitive conversion from Integer to an int.

4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?
  Ans. Static is a access modifier that it can be called without creating an instance.

5. Why can’t you access “non-static variables” in the “static” context?
  Ans. Because it require an instance to hold them.

6. What is a constructor? What does a “default constructor” look like?
  Ans. Constructor is the method that have the same name with its class name and it will do the code in the constructor 
       firstly when that class is created.
       public Constructor{
           id = "";
           name = "";
       } //defalt constructor

7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?
  Ans. String s1 is declared to create an new object, but String s2 is declared by telling "CSC105" is String.

8. What is the difference between the “==” operator and the “equals” method?
  Ans. "==" is used for comparing between numerical data.
       "equals" is a method for comparing between String data.

9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?
  Ans. String can't change their values normally, if you try to change the value program will create new variable instead change the value , but StringBuilder and StringBuffer can change their values freely.

10. What is the difference between the “final” keyword and the “finally” keyword?
  Ans. They are not concern.
       "final" is used for telling the variable is unchangeable.
       "finally" is used with try catch exception for fix the error or something wrong with the code.

11. What are Java’s “enum” classes?
  Ans. "enum" is used with the set of constants in the classes.

12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?
  Ans. It represents a group of objects that known as elements and used to pass around collections of objects.
