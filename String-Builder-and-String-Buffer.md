# String Builder:

## What is String Builder?

* StringBuilder in Java represents a mutable sequence of characters. 

* Since the String Class in Java creates an immutable sequence of characters.

* the StringBuilder class provides an alternative to String Class, as it creates a mutable sequence of characters.

* The function of StringBuilder is very much similar to the StringBuffer class.

* String Builder is not thread-safe and high in performance compared to String buffer.


## Constructors in Java StringBuilder Class:

* StringBuilder()--> Constructs a string builder with no characters in it and an initial capacity of 16 characters.

* StringBuilder(int capacity)--> Constructs a string builder with no characters in it and an initial capacity specified by the capacity argument.

* StringBuilder(CharSequence seq)--> Constructs a string builder that contains the same characters as the specified CharSequence.

* StringBuilder(String str)--> Constructs a string builder initialized to the contents of the specified string. 

## Various Methods of StringBuilder in Java:

* StringBuilder append (String s) :- This method appends the mentioned string with the existing string. You can also with arguments like boolean, char, int, double, float, etc.

* StringBuilder insert (int offset, String s) :- It will insert the mentioned string to the other string from the specified offset position. Like append, you can overload this method with arguments like (int, boolean), (int, int), (int, char), (int, double), (int, float), etc.

* StringBuilder replace(int start, int end, String s) :- It will replace the original string with the specified string from the start index till the end index.

* StringBuilder delete(int start, int end) :- This method will delete the string from the mentioned start index till the end index.


* StringBuilder reverse() :- It will reverse the string.

* char charAt(int index) :- It will return the character at the specified index

## Example:

public class Example {
    public static void main(String[] args) {
        StringBuilder stringBuilder = new StringBuilder();
        
        // Appending strings to the StringBuilder
        stringBuilder.append("Hello");
        stringBuilder.append(" ");
        stringBuilder.append("world");
        
        // Inserting characters at a specific position
        stringBuilder.insert(5, ",");
        
        // Deleting characters from the StringBuilder
        stringBuilder.deleteCharAt(5);
        
        // Converting StringBuilder to String
        String result = stringBuilder.toString();
        
        System.out.println(result); // Output: Hello, world
    }
}

## why string builder is not thread safe?

* StringBuilder is not thread-safe because its methods are not synchronized.

* In a multithreaded environment, when multiple threads access or modify the same StringBuilder object concurrently, there is a possibility of data corruption or inconsistent behavior if proper synchronization mechanisms are not in place.


### ****Unsynchronized Methods:****

* StringBuilder's methods, such as append(), insert(), delete(), etc., are not synchronized.

* Without synchronization, multiple threads can execute these methods concurrently on the same StringBuilder object, leading to race conditions and data corruption.

### ****No Internal Locking:****

* StringBuilder does not use internal locking mechanisms to ensure exclusive access to its data.

* Lack of internal locking means that multiple threads can access or modify the StringBuilder object simultaneously without any coordination, which can result in unpredictable behavior.

### ****Optimized for Single Thread:****

* StringBuilder is optimized for single-threaded scenarios where only one thread accesses or modifies the string at a time.

* It sacrifices thread safety in favor of better performance by avoiding the overhead of synchronization.

### ****Concurrency Concerns:****

* In a multithreaded environment, using StringBuilder without proper synchronization can lead to race conditions, data inconsistency, and other concurrency-related issues.

* Concurrent modifications by multiple threads can result in interleaved or partially completed operations, leading to corrupted or invalid string content.



# String Buffer:

## what is String Buffer?


* StringBuffer is a class in Java that provides a thread-safe, mutable sequence of characters. 

* It is similar to StringBuilder in functionality but differs in that its methods are synchronized, making it safe for use in multithreaded environments where multiple threads may concurrently access or modify the same StringBuffer object.

## Here are some important features and methods of the StringBuffer class:

1.  StringBuffer objects are mutable, meaning that you can change the contents of the buffer without creating a new object.

2.  The initial capacity of a StringBuffer can be specified when it is created, or it can be set later with the ensureCapacity() method.

3.  The append() method is used to add characters, strings, or other objects to the end of the buffer.

4.  The insert() method is used to insert characters, strings, or other objects at a specified position in the buffer.

5.  The delete() method is used to remove characters from the buffer.

6.  The reverse() method is used to reverse the order of the characters in the buffer.

## Important Constructors of StringBuffer class:

* StringBuffer(): creates an empty string buffer with an initial capacity of 16.

* StringBuffer(String str): creates a string buffer with the specified string.

* StringBuffer(int capacity): creates an empty string buffer with the specified capacity as length.


## Various Methods of StringBuffer in Java:

* append() : Used to add text at the end of the existing text.

* length() : The length of a StringBuffer can be found by the length( ) method

* capacity() : the total allocated capacity can be found by the capacity( ) method

* charAt() : This method returns the char value in this sequence at the specified index.

* delete() : Deletes a sequence of characters from the invoking object

* deleteCharAt() : Deletes the character at the index specified by the loc

*  ensureCapacity() : Ensures capacity is at least equal to the given minimum.

* insert() : Inserts text at the specified index position

* length() : Returns the length of the string

* reverse() : Reverse the characters within a StringBuffer object

* replace() : Replace one set of characters with another set inside a StringBuffer object

## Example:

public class Example {
    public static void main(String[] args) {
        StringBuffer stringBuffer = new StringBuffer();
        
        // Appending strings to the StringBuffer
        stringBuffer.append("Hello");
        stringBuffer.append(" ");
        stringBuffer.append("world");
        
        // Inserting characters at a specific position
        stringBuffer.insert(5, ",");
        
        // Deleting characters from the StringBuffer
        stringBuffer.deleteCharAt(5);
        
        // Converting StringBuffer to String
        String result = stringBuffer.toString();
        
        System.out.println(result); // Output: Hello, world
    }
}


 ## why string buffer is  thread safe?

* StringBuffer is thread-safe because all of its methods are synchronized.

### ****Synchronized Methods:****

* StringBuffer provides synchronized methods for all its operations like appending, inserting, deleting, and modifying strings.

* Synchronization ensures that only one thread can execute a method on a StringBuffer object at a time.

### ****Exclusive Access:****

* When a thread calls a synchronized method of a StringBuffer object, it acquires a lock on that object.

* While a thread holds the lock, other threads are prevented from executing synchronized methods on the same StringBuffer object until the lock is released.

### ****Prevents Race Conditions:****

* With synchronization, StringBuffer prevents race conditions where multiple threads accessing or modifying the same data could lead to unpredictable behavior or data corruption.

### ****Consistent State:****

* By ensuring that only one thread can modify the StringBuffer's internal state at a time, synchronization helps maintain a consistent and predictable state of the StringBuffer object.

### ****Safe Concurrent Access:****

* Because of its synchronized methods, StringBuffer allows multiple threads to safely access and modify the same string concurrently without causing data corruption or inconsistency.
























































































































































































