# Receiving messages in manual and automatic model

**NetTelebot** can receive your messages in 2 models. You can receive messages on demand (manual) or you can get messages automatically. NetTelebot currently uses **long polling** technique to get messages automatically.

## Receiving messages using getUpdates method (Manual)

This method receives latest messages sent to your bot.

```C#
var client = new TelegramBotClient()
{
    Token = "YOUR BOT TOKEN"
};
var updates = client.GetUpdates();
if (updates.Ok)
{
    foreach (var update in updates.Result)
    {
        Console.WriteLine(update.Message.From.FirstName);
    }
}
```

Remember this method just gets first 100 messages from the server, and will not get the rest of the messages. To get the rest of the messages you need to call this method with **offset** parameter.

### The offset parameter

Calling GetUpdates() method will return a class named: **GetUpdatesResult**. This class has a property named **Result** which is an array of **UpdateInfo** class. Each **UpdateInfo** class represents a message sent to your bot. Each UpdateInfo class has an identifier named **UpdateId**

If you get first 100 messages sent to your bot and want to get the rest of the messages, all you have to do is to take a look at the latest message (message number 100). It has an **UpdateId**, increment it (UpdateId + 1) and use it as offset parameter while calling GetUpdates() method:

```C#
var updates = client.GetUpdates();
var lastUpdateId = updates.Result.Last().UpdateId;
lastUpdateId++;
var nextUpdates = client.GetUpdates(lastUpdateId);
```

### The limit parameter

GetUpdates method gets maximum number of 100 messages. if you want to get less messages each time, you may use **limit** parameter.

```C#
var updates = client.GetUpdates(1); // Gets only one (1) message
```

## Receiving messages using StartCheckUpdates() method

TelegramBotClient class can automatically check for updates on a scheduled interval. It will raise an event named: **UpdatesReceived**. So all you have to do is to handle this event and call the **StartCheckUpdates()** method and wait for messages to be sent to your program:

```C#
static void Main(string[] args)
{
    var client = new TelegramBotClient()
    {
        Token = "",
        CheckInterval = 1000
    };
    client.UpdatesReceived += client_UpdatesReceived;
    client.GetUpdatesError += client_GetUpdatesError;
    client.StartCheckingUpdates();
//  Remember your application needs to enter a message loop, 
//   or otherwise it will be closed and you won't get updates anymore!
}

static void client_UpdatesReceived(object sender, TelegramUpdateEventArgs e)
{
    // messages will be delivered here
}

static void client_GetUpdatesError(object sender, UnhandledExceptionEventArgs e)
{
    Console.WriteLine("Error occured: {0}", ((Exception)e.ExceptionObject).Message);
}
```