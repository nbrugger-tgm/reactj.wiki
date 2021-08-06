# Table of content

* [Architecture & Use](#architecture--use)
* [Model](#model)
* [UI](#componentui)
    * [Bindings](#createbindingsreactivebinder)
        * [Bidirectional](#bidirectional-binding)
* [Code example](#full-code)

# Getting Started

The goal here is to explain the basic functionality and show examples of how to use them

### Architecture & Use

ReactJ does a very similar thing to VueJS, react or Angular but for java. If you already know what
these Frameworks do you can skip this section.

If you don't know, here is what ReactJ does in short. Normalie if you create a Java UI you try to
follow the MVC model, and also if you don't you want to store things that happen in the UI into
objects. For example if the user enters his username and password into an login form you will create
a login attempt and send it to a server. Or the other way around, you have a `Setting` object and
you want to display it on the UI, and if the user changes something in the UI the changes are stored
in the object. ReactJ does this for you more or less automatically.

It updates values/fields in the UI if the object they originate from changes, and it writes changes
that happen in the UI into the object. In the end of the day its a fully automatic MVC lib.

## Model

The first thing needed is the Model. The model is the data, might it be your setting/preferences
object or a Todo-task.

#### [Detailed Guide](Models)

#### Pojo

When creating the class you do not need to do anything extraordinary. But it is **very important**
that you fully encapsulate all fields/attributes. This means that every attribute/field of the class
is `private`. If you need to access the fields (for non-ui things) you need to create getters and
setters

> Getters and setters are not necessary, the fields just have to be private!

```java
public class Preferences{
    private float volume = 0.5;
    public float getVolume(){
        return volume;
    }
}
```

***

#### Reactivity

In order to make this class useful to ReactJ you have to make it `reactive`. This can be done in
several ways. The detailed description can be found [here](Models). We will just go with the easiest
approach.

Add `ProxySubject` as markup interface

```java
public class Preferences implements ProxySubject { 
```

You do not need to implement anything

***

#### Instanciation

The last step is to create one or multiple instances the class. Here comes the biggest difference
from plain Java

```java
Preferences pref = ReactiveObject.create(Preferences.class);
```

If `Preferences` has an constructor you would use it like this:

```java
public Preferences(float volume){
    ...
}
```

```java
//                                       class              constructor parameters
Preferences pref = ReactiveObject.create(Preferences.class, 0.2f);
```

> **Objects created directly with the constructor won't work**
> ```java
> new Preferences(0.2f);
> ```
> is **BAD**

To prevent such cases we advise to make the constructor private or protected

## Component/UI

> I use swing in this example, but every UI framework is compatible. Further if you use swing you should use `reactj-swing` which contains "ready to use" components

A more detailed description can be found here : [Components](Components)

The Component is what the object will be displayed onto. Its not the whole UI it is just for a
Preferences Object.

```java
public class PreferenceView extends ReactiveView<JPanel, Preferences> {
```

* `JPanel` : the class used as base of the View
* `Preferences` : the model to display

As `ReactiveView` is an abstract class you have to implement 3 methods.

### `createView()`

This method creates the visual components

```java
protected JPanel createView() {
    JPanel panel = new JPanel();
    slider = new JSlider(0,100);
    reset = new JButton("Reset");
    panel.add(slider);
    panel.add(reset);
    return panel;
}
```

Note that `slider` and `reset` are both fields of `PreferenceView`

```java
public class PreferenceView extends ReactiveView<JPanel, Preferences> {
    private JSlider slider;
    private JButton reset;
```

***

### `createBindings(ReactiveBinder)`

#### [Detailed Documentation](Binding)

This is the most important part. In here we tell the View

1. Where and how to display values from the object
2. When to update to object
3. How to read the values from the UI

In our case we are about to *bind `volume` to `slider::setValue`*. -> when volume changes
call `setValue` on `slider`

```java
public void createBindings(ReactiveBinder<Preferences> binder) {
    binder.bind("volume", slider::setValue);
}
```

But this has 2 flaws.

1. When the UI changes the object does not
2. the volume is a *`float`* value between 0.0 and 1.0 while *`slider`* uses values between 0 and
   100

Lets address the second issue first, so we need to convert `float 0-1` to `int 0-100`. Lets create a
lambda for it

```java
(value) -> (int)(value*100)
```

now we just need to add this lambda as parameter

```java
binder.bind("volume", slider::setValue,i -> (int)(i*100));
```

This lambda acts as a converter, you also need this if the type is not matching.

***

### Type converting

Lets imagine `slider` is a *JLabel* so it just accepts text(strings). So we need to convert from
float to string

```java
binder.bind("volume", slider::setText,Float::toString);
```

***

### Bidirectional Binding

For now the UI changes when the object does but not the other way around. But we want to store
changes in the ui to be reflected in the object.

To do this we need to do two things:

1. Creating a bidirectional binding
2. Tell the UI *when* to update the object

The second step is if you don't want changes to be immediately importet. Like in a setting menue
where you have to click `apply`.

To create a bidirectional binding we use `bindBi` and we need to specify how to get the value out of
the UI (in this case slider.getValue()).

##### Bind "volume" to `slider::setValue` and "slider::getValue"

```java
bindBi("volume", slider::setValue, slider::getValue, out -> out/100f, in -> (int)(in * 100)); 
```

With this code in place the "volume" of the Properties class is fully connected to the UI.<br/>
This time there are to converters needed. One to convert the value from the UI to the value for the
model (dividing by 100f) and one to convert the value (as before) to an int by multiplying with 100.

There are now two ways to react to the change

1. The user presses the "Reset" Button
2. The user changes the slider (what we are going for)

```java
slider.addChangeListener(binder::react);
```

This means if the slider changes react to the changes in the UI

## Controller

The only thing missing is the controller, luckily you dont need to worry about it as a View contains
its own controller.

```java
PropertiesView pv = new PropertiesView();
JPanel component = pv.getView();
pv.setData(objectOfChoice);
```

### That's it! Now its up to you to use the JPanel as you wish or to change the object by free will and you never need to worry about your UI again

# Full code

## `Properties.java`

```java
public class Preferences implements ProxySubject{
    private float volume = 0.5f;
    
    protected Preferences(float volume){
        this.volume = volume;
    }
    public float getVolume(){
        return volume;
    }
}
```

## `PreferenceView.java`

```java
public class PreferenceView extends ReactiveView<JPanel, Preferences> {
    private JSlider slider;
    private JButton reset;
    
    @Override
    protected JPanel createView() {
        JPanel panel = new JPanel();
        slider = new JSlider(0,100);
        reset = new JButton("Reset");
        panel.add(slider);
        panel.add(reset);
        return panel;
    }
    public void createBindings(ReactiveBinder<Preferences> binder) {
        binder.bindBi("volume",
            slider::setValue, slider::getValue,
            out -> out/100f,
            in -> (int)(in * 100)
        ); //just multiline to be readable better
        slider.addOnChangeListener(binder::react);
    }
}
```

## `Main.java`

```java
class Main {
	public static void main(String[] args) {
		JFrame frame = new JFrame();
		frame.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);
		frame.setVisible(true);
		
		Properties props = ReactiveObject.cerate(Properties.class,0.2f);
		PropertiesView view = new PropertiesView();
		view.setData(props);
		
		frame.getContentPane().add(view.getView());
	}
}
```