1 - Install this [Nuget Package](https://www.nuget.org/packages/Slack.Exception.Send)

2 - On your start appliction, create a new configuration of Slack.Exception.Send
```csharp
SlackExceptionSend.Start(new Config
{
    WebHookUrl = "YOUR WEBHOOK URL TO TEST HERE"
});
```
3 - Finish! You can use ex.SendToSlack() on exceptions to be your aplication will be solid!