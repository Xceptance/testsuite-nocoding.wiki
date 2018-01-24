[Beanshell](http://www.beanshell.org/) commands can be used via [variables](yaml#variables).

#### Available commands

Here is a list of all available commands:


#### Add new commands

To add new commands, you need a class, that adds the functionality as static method, and register it with Beanshell. 

Assume, that you need a method, that returns a random number between a minimum and a maximum. You want to receive a random number with the following command: `${MYRANDOMNUMBER.getRandomNumberBetween(minimum, maximum)}`

* **Writing the class**

For this, you would create a class and name it, for example, _RandomNumberGenerator_. The class could look something like this:

```java
package com.xceptance.xlt.nocoding.util.variableResolver;

public class RandomNumberGenerator
{
    public static int getRandomNumberBetween(int min, int max) {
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