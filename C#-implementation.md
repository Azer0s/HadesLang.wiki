## Registering a custom function

```csharp
var interpreter = new Interpreter(new ConsoleOutput(),new ConsoleOutput()/*Or your custom output*/);
interpreter.RegisterFunction(new Function("print", a =>
{
    a.ToList().ForEach(Console.WriteLine);
    return string.Empty;
}));
```

## Register an alias in C#
```csharp
Evaluator.AliasManager.Add("clear","cls");
```

## Debugging your code

```csharp
HadesDebugger.EventManager.OnInterrupted += (c) => 
{
    Console.WriteLine(c.VarDump);
    //Return true when you´re finished doing stuff
    return true;
};
```

## Implementing a custom input/output system

```csharp
public class MyCustomOutput : IScriptOutput
{
    //Implement missing members
}
```