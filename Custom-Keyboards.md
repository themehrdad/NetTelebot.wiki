# Custom keyboards

Custom keyboards are supported by Telegram. [More information](https://core.telegram.org/bots#keyboards)

When you send a message to a user, you can specify a custom keyboard. You need to do as follow:

```C#
            KeyboardButton[] lines1 =
            {
                new KeyboardButton {Text = "Button1"},
                new KeyboardButton {Text = "Button2"},
                new KeyboardButton {Text = "Button3"},
                new KeyboardButton {Text = "Button4"}
            };

            KeyboardButton[] lines2 =
            {
                new KeyboardButton {Text = "Button5"},
                new KeyboardButton {Text = "Button4"}
            };

            KeyboardButton[][] keyboard =
            {
                lines1, lines2
            };

            ReplyKeyboardMarkup replyMarkup = new ReplyKeyboardMarkup
            {
                Keyboard = keyboard,
            };

```

Keyboards are 2 dimensional arrays of strings (Arrays of Arrays of KeyboardButton). An array for each line of keys on the keyboard and all lines in an array to define the complete keyboard.

### Sending custom keyboards

```C#
client.SendMessage(chatId, "Please select an option", 
    replyMarkup: keyboardMarkup);
```