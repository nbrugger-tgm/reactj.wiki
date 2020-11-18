> This guide **does not** shows all the features but just enables you to start using the most important things

# Getting Started

### The UI

The first thing you will need is a UI to display your object on. The framework (eg. Swing or Fx) does not matters. When creating the UI 2 things need to be ensured:

* All components need to have methods to set and get their content
* All components need to be accessible
<br>
<br>


### The Object

You will need an object to display onto the UI. The only requirement is to use *[encapsulation](https://de.wikipedia.org/wiki/Datenkapselung_(Programmierung))* that means:

* All attributes(fields) need to be private
* All attributes have regarding setters and getters

**Example**
```java
class Progress {
  private double progress;

  public double getProgress() {
    return progress;
  }

  public void setProgress(double progress) {
     this.progress = progress;
  }
  public Progress(){}
}
```

<br><br>
### Binding

This is the most important part. Here you link up the UI with the Object.

The UI defines what to display where and what to update and what not

To create a binding View you need to extend the class `ReactiveView`. This class has many (3) generics don't worry

**Example**
```java
public class PersonView extends ReactiveView<PersonController, JPanel, ReactiveProxy<Progress>>
```
* `PersonController` is just an empty class that will be used for non reactive listeners. (*user-created*)
* `JPanel` in this example i used Java Swing and this is the class your component is based of (the base component of the element)
* `ReactiveProxy<...>` This class wraps a class to make it reactive
* `Progress` the class of the object before

As `ReactiveView` is abstract you need to implement this methods:

**createView() : JPanel**

Just the creation of the UI nothing special in here
```java
panel = new JPanel();
surnameInput = new JTextField();
genderJComboBox = new JComboBox<>(Gender.values());
selectButton = new JButton("Reset");


panel.add(surnameInput);
panel.add(genderJComboBox);
panel.add(selectButton);

return panel;
```

**registerListeners(PersonController)**
Here you can add custom listeners, like for buttons that are not bound to properties of the object
```java
selectButton.addActionListener(controller::reset);
```

**createBindings(ReactiveBinder)**
Here is the place where you do the actual linking.
There are 2 methods you need to know in order to link the UI to properties

* `ReactiveBinder.bind(property,displayFunction,converter)` Binds a property **omni-directional** to the UI component. So the Objects does **not** changes when the UI does
    * `property`: *String* name of the property inside the object (eg. `"gender"`)
    * `displayFunction` : *function* the function used to change the content of the component (eg `genderChooser::setSelectedItem`)
    * **optional** `converter` : *function* the function used to convert the property of the object (eg enum) into the type the UI component accepts (eg `Enum::name`) 
* `ReactiveBinder.bindBi(property,displayFunction,reciveFunction,toModelConverter,toUIConverter)`
    * Does the same thing as `bind` just **bi-directional** meaning that when you change the value in the UI the object changes with it
    * `reciveFunction` : *function* the function to get the new value of the component (eg. `genderChooser::getSelectedItem`)

After you have done all that there is only one thing left to do : Tell the bindings when to react.

For this to happen you need to add listeners to the components and send signals to `ReactiveBinder.react`

**Complete example**
```java
public void createBindings(ReactiveBinder bindings) {
  bindings.bindBi("surename", surnameInput::setText, surnameInput::getText);
  surnameInput.getDocument().addUndoableEditListener(bindings::react);
  //surnameInput.addActionListener(bindings::react); //this reacts only when enter is hit

  bindings.bindBi("gender", genderJComboBox::setSelectedItem, genderJComboBox::getSelectedItem);
  genderJComboBox.addActionListener(bindings::react); //use method references for convenience
}
```