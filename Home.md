Welcome to the java-tdd-workshop wiki!

# Run Java on CMD

ใช้สำหรับตรวจสอบ version ของจาวา
````
java -version
javac -version
````

ใช้สำหรับตั้ง path แต่เป็นแบบชั่วคราวเท่านั้น
ถ้าปิด cmd ไปแล้วจะต้องตั้งค่าใหม่อีกครั้ง
```
set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_131
set PATH=.;%JAVA_HOME%\bin;%PATH%
```

**Hello.java** แบบไม่มี package
````
     public static void main(String ... args){
          System.out.println("Hello World");
     }
}
````
คำสั่งสำหรับรันโปรแกรมคือ
```
java Hello.java
javac Hello
```

**Hello.java** แบบมี package
````
package demo;

public class Hello {
     public static void main(String ... args){
          System.out.println("Hello World");
     }
}
````

เมื่อมี package จะต้องตั้ง classpath

````
javac -d classes Hello.java
mkdir classes
set CLASSPATH=.;D:\classes;%CLASSPATH%
````
แล้วจึงใช้คำสั่งนี้รันโปรแกรม
````
java Hello.java
javac demo.Hello
````

# Clone Project from GitHub