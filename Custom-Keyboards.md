## Custom keyboards

Custom keyboards are supported by Telegram. [More information](https://core.telegram.org/bots#keyboards)

When you send a message to a user, you can specify a custom keyboard. You need to do as follow:

```C#
            var line1 = new string[] { "Button 1", "Button 2" };
            var line2 = new string[] { "Button 3", "Button 4" };
            var lines = new string[][] { line1, line2 };
            var keyboardMarkup = new ReplyKeyboardMarkup()
            {
                Keyboard = lines,
                OneTimeKeyboard = true,
                ResizeKeyboard = true,
                Selective = true
            };
```

Keyboards are 2 dimensional arrays of strings (Arrays of Arrays of String). An array for each line of keys on the keyboard and all lines in an array to define the complete keyboard.

### Sending custom keyboards

```C#
client.SendMessage(chatId, "Please select an option", 
    replyMarkup: keyboardMarkup);
```