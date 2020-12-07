This project contains a TestSendException.cs class

Set your webhook url on ctor

TestSendException

public TestSendException()
        {
            SlackExceptionSend.Start(new Config
            {
                WebHookUrl = "YOUR WEBHOOK URL TO TEST HERE"
            });
        }

Run!