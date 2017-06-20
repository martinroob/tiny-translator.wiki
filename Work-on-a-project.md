# Work on a project
The home page shows you an overview of all projects you are currently working on.

Select the one you want to use by clicking the fat green floating action button (![21_translatebutton](https://user-images.githubusercontent.com/1567462/27335985-8681a702-55ce-11e7-8457-042c41bb19ec.png)) with the translate symbol.

This will open the translation page:

![5_allunits](https://user-images.githubusercontent.com/1567462/27330668-beaf6a1a-55ba-11e7-9630-69be9bc02bcc.png)

## List of messages
The translation page show a list of messages on the left side and a translation editor for the currently selected message.

By default the list shows you all currently untranslated messages.
You can switch to all messages (shown in the screenshot above) or you can filter by a specific substring to show only those messages that contain the substring (*project* in the example):

![6_search](https://user-images.githubusercontent.com/1567462/27330666-beadcdcc-55ba-11e7-8cc9-7f537e473096.png)

## Translation Editor
The right side of the translation page shows the currently selected message.
You see the `ID`, a hint about the source of the message, and the original message.

In the black framed box you see the translation of the message.
You can edit it here.
When finished you can change to the next message (or to the previous one).
This will accept your changes as new translation.

You can also used the `mark as translated` button to accept the changes.

### Normalization mode
The simplest case of a message to translate is just a small piece of text.
But there can be some structure.
The text can contain **placeholders**, variable parts that will be filled at runtime with some values.
The text can contain some **formatting** like bold face or italic.
And the text can contain **ICU messages**

All these cases are handled by some special XML markup in the message.
The exact markup depends on the format of the translation file.
So XLIFF 1.2 uses a special markup, XLIFF 2.0 uses another totally different one, and XMB/XTB uses a third one.

If you switch on the toggle button `Normalization mode` you see a format independend message:

![8_normalized_on](https://user-images.githubusercontent.com/1567462/27330667-beae54a4-55ba-11e7-8175-64d7b28cea2a.png)

The normalized format is quite simple.
* Placeholders are shown as `{{0}}` `{{1}}` ...
* formatting markup is shown as simple html like `<b>a bold text</b>` or `a line<br/>second line`.
* for ICU Messages there is a special editor

If you deselect the toggle button `Normalization mode`, you can see the native markup:

![9_normalized_off](https://user-images.githubusercontent.com/1567462/27330670-bec4313e-55ba-11e7-9ed4-291b041e4448.png)

(The screenshot shows the markup of a placeholder in XLIFF 1.2 format).

In normalization mode there are some checks for potential errors or warnings.
For example, you should not add or remove any markup in your translation, that was not contained in the original.
And you are not allowed to add placeholders.

![17_warning_tag](https://user-images.githubusercontent.com/1567462/27333856-a124eb84-55c7-11e7-95a5-580280f581ca.png)

![18_warning_ph](https://user-images.githubusercontent.com/1567462/27333857-a14eebe6-55c7-11e7-8e3e-3534949fa967.png)

For ICU Messages there is a special editor that knows what parts of the message can be translated:

![10_icu_normalized_on](https://user-images.githubusercontent.com/1567462/27330675-bed77d16-55ba-11e7-818f-3f777645088b.png)

This is an example of an ICU plural message. You can translate the 3 included messages, but you cannot change the selectory (`=0`, `=1`, `other`).

Again, if you switch of normalization mode you end up with the native message:

![11_icu_normalized_off](https://user-images.githubusercontent.com/1567462/27330671-bec8caa0-55ba-11e7-8ab5-c1c523b084c5.png)

## Export your work
When you walked through all messages and translated them the status finally shows `100% translated`.
You are now ready to give back the translation file to the translator.

Continue with [[Export your work]]
