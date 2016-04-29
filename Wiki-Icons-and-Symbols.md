<h1 align="center">Navigation</h1>

# Java Interfaces

But wait, my manager has given me a set of strict specifications every class to create, but has told me you can implement it in whichever way you want. Incidentally, Java has a nifty feature of Interfaces which does exactly that!

```java
interface Car {
    public String getName();
    public String getManufacturerName();
}

class ElectricCar implements Car {

    private String name;
    private String manufacturerName;

    public ElectricCar(String name, String man) {
      this.name = name;
      this.manufacturerName = man;
    }

    public void charge() {
     System.out.println("Charging ...");
    }

    // Getter method
    public String getName() {
        return name;
    }
      // Getter method
    public String getManufacturerName() {
        return manufacturerName;
    }
}
```

<kbd><a href="https://repl.it/CJZa/0"><img src="https://i.imgur.com/80UCMbk.png"> <strong>REPL it!</strong> :rocket: </a></kbd>
<kbd><a href="http://jsbin.com"><img src="http://i.imgur.com/wBLOt8L.png"> <strong>JSBin Demo</strong> :rocket: </a></kbd>

So interface basically binds you to a contract to follow, where you must _implement_ all the methods. If you don't, the compiler will complain! Know more about the [awesome power of Interfaces here](Java-Interfaces).

----
<div align="left">
  <kbd><a href="Java-Intro">:point_left: <b>Java Intro</b></a></kbd>
</div>

<div align="center">
  <kbd><a href="Java-Basics"> :point_left:<br><b>Prev</b></a></kbd> <b>|</b> <kbd align="center"><a href="Java">:book:<br><b>Home</b></a></kbd> <b>|</b> <kbd><a href="Java-Inheritance-Basics"> :point_right:<br><b>Next</b></a></kbd><br>
</div>

<div align="right">
  <kbd><a href="Java-Interface-Basics"><b>Java Interface Basics</b> :point_right:</a></kbd>
</div>