# What is string?

String is nothing but a sequence of characters, for e.g. “Hello” is a string of 5 characters. In java, string is an immutable object which means it is constant and can cannot be changed once it has been created. In this tutorial we will learn about String class and String methods in detail along with many other Java String tutorials.

# String Methods:

The java.lang.String class provides a lot of methods to work on string. By the help of these methods, we can perform operations on string such as trimming, concatenating, converting, comparing, replacing strings etc.

Java String is a powerful concept because everything is treated as a string if you submit any form in window based, web based or mobile application.

#  UpperCase() and toLowerCase() method

The java string toUpperCase() method converts this string into uppercase letter and string toLowerCase() method into lowercase letter.
The string trim() method eliminates white spaces before and after string.

String s="  Sachin  ";  
System.out.println(s)   
System.out.println(s.trim()); 

#  startsWith() and endsWith() method

String s="Sachin";  
 System.out.println(s.startsWith("Sa"));//true  
 System.out.println(s.endsWith("n"));//true  

#  # charAt() method

The string charAt() method returns a character at specified index.

String s="Sachin";  
System.out.println(s.charAt(0));//S  
System.out.println(s.charAt(3));//h 
 
 # # length() method

The string length() method returns length of the string.

String s="Sachin";  
System.out.println(s.length());//6  

# #  valueOf() method

The string valueOf() method coverts given type such as int, long, float, double, boolean, char and char array into string.

int a=10;  
String s=String.valueOf(a);  
System.out.println(s+10);

#  # replace() method

The string replace() method replaces all occurrence of first sequence of character with second sequence of character.
    
System.out.println(replaceStrin)

# Mutable object

This is in contrast to a mutable object, which can be modified after it is created. In some cases, an object is considered immutable even if some internally used attributes change but the object's state appears to be unchanging from an external point of view.
 

# # immutable object:


In java, string objects are immutable. Immutable simply means unmodifiable or unchangeable.

Once string object is created its data or state can't be changed but a new string object is created.

# # Difference between mutable and immutable objects:

Mutable objects have fields that can be changed, immutable objects have no fields that can be changed after the object is created.

A very simple immutable object is a object without any field. (For example a simple Comparator Implementation).

class Mutable{
  private int value;

  public Mutable(int value) {
     this.value = value;
  }

  getter and setter for value
}

class Immutable {
  private final int value;

  public Immutable(int value) {
     this.value = value;
  }


