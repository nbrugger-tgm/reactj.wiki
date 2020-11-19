# Reactive Objects

Reactive Objects are the objects are the objects that the UI reacts to.

There are multiple ways of creating such an object :

## ReactiveProxy
Reactive Proxys automatically warp any class to make them reactive

**Pros** :

* No need to touch the data objects themself
* Very easy use. Just one line will cover you

**Cons** :

* You cannot instantane the class with the constructor
* You need to declare a constructor even if its an empty one

**Example**
```java
class Person{
  private String name;
  public void setName(String name){
    this.name = name;
  }
  public Person(){}
}
```
Proxy creation
```java
ReactiveProxy<Person> personProxy = ReactiveObject.create(Person.class);
Person person = personProxy.object;
```
**Constructor Parameters**
In the case you have one or more constructor parameters you pass them to `create` after the class
```java
public Person(String name)
```
```java
ReactiveObject.create(Person.class,"NameForConstructor")
```
**Customization**
You can customize the way the proxy reacts. (`proxy.reactive.setStrategy(ReactStartegy)`)

* `REACT_ON_SETTER` The object will send a signal to the UI every time a *setter* is called
* `REACT_ON_ALL` The object will send a signal to the UI for *every* method call (not recommended)
* `REACT_ON_CUSTOM` The object will send a signal to the UI every time one of the method names defined via `reactive.reactTo(String...)` is called

## Extending `ReactiveObject`

For this use case your Class will extend `ReactiveObject` and call the `react()` method whenever you like to do it

**Pros**

* Flexible and customize-able react behavior (you can define very precisely when to react)
* Clear behavior. Looking at your code will reveal when the UI does reacts and when not
* The object can be directly used in the UI without any wrapping

**Cons**

* Adds a little more code (eg a `react` call per setter)
* You cannot extend from a different class

**Example**
```java
class Person extends ReactiveObject {
  private String name;
  public void setName(String name){
    this.name = name;
    react()
  }
}
```
```java
Person p = new Person();
//can directly used for views or Reactive controllers
```

## ReactiveObject member

This scenario is similar to the one above but we do not extend `ReactiveObject` but we add a property

**Pros**

* Same as above
* You can extend from a different class

**Cons**

* Same as above
* You **cannot** use the object itself within a ReactiveView or ReactiveController

**Example**
 ```java
class Person {
  private String name;
  public final ReactiveModel reactive = new ReactiveModel(this);

  public void setName(String name){
    this.name = name;
    reactive.react()
  }
}
```
```java
Person p = new Person();
//You have to use p.reactive for adding to a UI
```
