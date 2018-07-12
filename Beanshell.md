[Beanshell](http://www.beanshell.org/) commands can be used via [variables](yaml#variables). Most of this section does not rely on programming knowledge. However, if you wish to extend the list of commands, some programming knowledge may be helpful.

* [Available commands](#available)
* [Using more commands](#moreCommands)
  * [Static commands](#staticCommands)
  * [Non-static commands](#nonStaticCommands)

<a name="available">
#### Available commands

Here is a list of all available commands:

* `${NOW.toString()}`: Returns the current time in milliseconds
* `${RANDOM.Number(int)}`: Returns a number between 0 and the provided argument
* `${RANDOM.Number(int, int)}`: Returns a number between the first and second int
* `${RANDOM.String(int)}`: Returns a string with the length of the provided argument. Characters are chosen from the Latin alphabet (a-z, A-Z).
* `${RANDOM.String(String, int}`: Returns a string with the length of the provided argument. Characters are chosen from the String argument.
* `${RANDOM.DigitString(int)}`: Returns a string of digits with the length of the provided argument.
* `${RANDOM.Email()}`: Returns a string, that specifies an email. The local-part is 5 characters long. The domain is also 5 characters long and has a ".com" at the end
* `${RANDOM.Email(int)}`: Like _${RANDOM.Email()}_, but the number of characters for the local-part and domain is the same as the provided argument.
* `${RANDOM.Email(int, int)}`: Like _${RANDOM.Email()}_, but the number of characters for the local-part is the same as the first argument, and the number of characters for the domain is the same as the last argument.
* `${DATA.}`: For methods starting with _DATA_, take a look at the [GeneralDataProvider](https://lab.xceptance.de/releases/xlt/latest/apidoc/com/xceptance/xlt/api/data/GeneralDataProvider.html). All methods are useable by simply writing `${DATA.<methodName>}` and exchanging _<methodName>_ with the name of the method you want to use. Don't forget the parameters!
* `${DATE.}`: Methods starting with _DATE_ rely on [java.util.Date](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html). Therefore, take a look at the class to see all available methods.

<a name="moreCommands">
### Using more commands

<a name="staticCommands">
#### Static commands

Static methods can easily be used. However, you need to specify the full path to the class (including packages). Therefore, assume you want to use `Random.nextInt()`, you have to specify it like this:
```
java.util.Random.nextInt()
```
since the Random.class is in the package `java.util`.


<a name="nonStaticCommands">
#### Non-static commands

To add new commands, you need a class, that adds the functionality as static method, and register it with Beanshell Interpreter. 

Assume, that you need a method, that returns a random number between a minimum and a maximum. You want to receive a random number with the following command: `${MYRANDOMNUMBER.getRandomNumberBetween(minimum, maximum)}`

* **Writing the class**

For this, you would create a class and name it, for example, _RandomNumberGenerator_. The class could look something like this:

```java
package com.xceptance.xlt.nocoding.util.variableResolver;

public class RandomNumberGenerator
{
    public int getRandomNumberBetween(int min, int max) {
        // ...
    }
}
```

* **Register with Beanshell**

To register the new class with its method in the beanshell interpreter, you need to open the file `com.xceptance.xlt.nocoding.util.variableResolver.VariableResolver`.
Search the constructor _VariableResolver(GeneralDataProvider), which looks something like this:

```java
public VariableResolver(final GeneralDataProvider dataProvider)
{
    interpreter = new Interpreter();
    try
    {
        interpreter.set("NOW", new ParameterInterpreterNow());
        interpreter.set("RANDOM", new ParameterInterpreterRandom());
        interpreter.set("DATE", new Date());
        interpreter.set("DATA", dataProvider);
    }
    catch (final EvalError e)
    {
        e.printStackTrace();
    }
}
```

Now you simply need to add this line in the try-block:
`interpreter.set("MYRANDOMNUMBER", new RandomNumberGenerator());`

With this, you can now get a random number with `${MYRANDOMNUMBER.getRandomNumberBetween(minimum, maximum)}`.