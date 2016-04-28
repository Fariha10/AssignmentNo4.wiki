## HashSet vs HashMap

                                  Differences



**HASHSET:**
***

* HashSet class implements the Set interface
* In HashSet we store objects(elements or values) e.g. If we have a HashSet of string elements then it could depict a set of HashSet elements: {“Hello”, “Hi”, “Bye”, “Run”
* HashSet does not allow duplicate elements that means you can not store duplicate values in HashSet.
* HashSet permits to have a single null value.


**HASHMAP:**
***

* HashMap class implements the Map interface
* HashMap is used for storing key & value pairs. In short it maintains the mapping of key & value (The HashMap class is roughly equivalent to Hashtable, except that it is unsynchronized and permits nulls.) This is how you could represent HashMap elements if it has integer key and value of String type: e.g. {1->”Hello”, 2->”Hi”, 3->”Bye”, 4->”Run”}
* HashMap does not allow duplicate keys however it allows to have duplicate values
* HashMap permits single null key and any number of null values.


## ArrayList Vs Vector:


**Synchronization:** 
* ArrayList is non-synchronized which means multiple threads can work on ArrayList at the same time. For e.g. if one thread is performing an add operation on ArrayList, there can be an another thread performing remove operation on ArrayList at the same time in a multithreaded environment

while Vector is synchronized. This means if one thread is working on Vector, no other thread can get a hold of it. Unlike ArrayList, only one thread can perform an operation on vector at a time.


**Resize:**

* Both ArrayList and Vector can grow and shrink dynamically to maintain the optimal use of storage, however the way they resized is different. ArrayList grow by half of its size when resized while Vector doubles the size of itself by default when grows.

**Performance:**

* ArrayList gives better performance as it is non-synchronized. Vector operations gives poor performance as they are thread-safe, the thread which works on Vector gets a lock on it which makes other thread wait till the lock is released.

**fail-fast:**

* First let me explain what is fail-fast: If the collection (ArrayList, vector etc) gets structurally modified by any means, except the add or remove methods of iterator, after creation of iterator then the iterator will throw ConcurrentModificationException. Structural modification refers to the addition or deletion of elements from the collection.

As per the Vector javadoc the Enumeration returned by Vector is not fail-fast. On the other side the iterator and listIterator returned by ArrayList are fail-fast.

**Who belongs to collection framework really?**

* The vector was not the part of collection framework, it has been included in collections later. It can be considered as Legacy code. There is nothing about Vector which List collection cannot do. Therefore Vector should be avoided. If there is a need of thread-safe operation make ArrayList synchronized as discussed in the next section of this post or use CopyOnWriteArrayList which is a thread-safe variant of ArrayList


## Queue Implementation

`public class queue {

int []que=new int[10];

int front;

int rear;
public queue(){

 this.front = -1;

 this.rear =  -1;

  }
void enque(int num){

 if(front == -1)

     front = 0;

     if (rear == (10 - 1))

     System.out.println("queue is full so enque not possible");

 else

     this.que[++rear]=num;
}

public int deque(){

int num = 0;

if(front == -1)
{

System.out.print("queue Empty");
}

else

{

num=que[front++];

System.out.println("dequeue num is:="+num+"\n");
}

return num;

}

void disply(){

   if(this.front == -1 )

     System.out.println("queue is empty");

 else

     for( int i = front ; i < rear ; i++ )

         System.out.print(que[i]+" ");

     }

public static void main(String[] args) {

     queue obj=new queue();

        obj.enque(9);

        obj.enque(6);

        obj.enque(4);

        obj.enque(5);

        obj.enque(3);

        obj.enque(2);

        obj.enque(5);

        obj.enque(6);

        System.out.println("queue element befor dequeue");

        obj.disply();

        obj.deque();

        obj.deque();

        obj.deque();

        obj.deque();

        System.out.println("stack element after dequeue");

        obj.disply();

}
}`

## Stack Implementation

`package practice;

import java.util.EmptyStackException;

import java.util.Stack;

public class practice {

static void showpush(Stack s, int a) {

  st.push(new Integer(a));

  System.out.println("push(" + a + ")");

  System.out.println("stack: " + s);
}

static void showpop(Stack s)

{ System.out.print("pop -> ");

  Integer a = (Integer) s.pop();

  System.out.println(a);

  System.out.println("stack: " + s);
}

public static void main(String args[]) {

  Stack s = new Stack();

  System.out.println("stack: " + s);

  showpush(s, 15);

  showpush(s, 25);

  showpush(s, 100);

  showpop(s);

  showpop(s);

  showpop(s);

  try {

     showpop(s);

  } 
   catch (EmptyStackException e) 

   {

     System.out.println("empty stack");
  }
} 
}`