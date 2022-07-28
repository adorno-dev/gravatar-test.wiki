## How to use

#### Add package
```
dotnet add package Gravatar
```
#### Code
```csharp
using Gravatar;

public class AnyClass
{
    public void AnyMethod(string email)
    {
        var gravatar = email.ToGravatar();
    }
}
```