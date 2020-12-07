This project contains a TestSendException.cs class

Set your webhook url on ctor

```csharp

public TestSendException()
{
  SlackExceptionSend.Start(new Config
  {
     WebHookUrl = "YOUR WEBHOOK URL TO TEST HERE"
  });
}
```

Run tests!