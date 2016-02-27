TypedTextField (e.g only Long, only Double)

```JAVA
 /**BigIntTextField -> format: ######**/
TypedTextField typedTextField = new TypedTextField();
typedTextField.setValidator(TextFieldValidator.BIG_INT);

/**FloatTextField -> format: ##.### **/
TypedTextField typedTextField2 = new TypedTextField();
typedTextField2.setValidator(TextFieldValidator.DOUBLE);
```

TimeTextField allows only time input. (HH:mm and HH:mm:ss)
```JAVA
/**HourMinTextField**/
HourMinTextField timeTextField = new HourMinTextField();

/**HourMinTextField**/
HourMinSecTextField fullTimeTextField = new HourMinSecTextField();
```