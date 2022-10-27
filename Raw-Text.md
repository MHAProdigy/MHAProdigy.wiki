# Description:
Certain features utilise this class to simplify code or in general the JSON raw text format.

## Configuration reference (case insensitive):
* `<t>Text</t>` - defines a **Text Segment**.
* `<next>` - This should be used between **Text Segment**s.
* `<br>` or `\n` - Can be used as a line-break character.

### Each text segment can have one of the following:
* `<h>Text</h>` - Text shown when hovered over the **Text Segment**.
* `<c>/commad</c>` - Description of this is a command sent by the user who clicked. Technically you can remove the `/` in order to send basic messages.
* `<sc>Suggested command</sc>` - Much like the above, it doesn't need to be a command. When clicked, the text inside is pasted into the user's chat input.
* `<url>URL</url>` - URL opened on click.
* `<p=(pageNumber)>` - When clicked, the user is redirected to that page of the opened book.

---

## Examples:
```
<t>Hello There!</t><h>Hi!</h><c>cmi heal</c>

<t>Section One</t><sc>Suggested text</sc><next>
<t>Second section</t><next>
<t>Third section</t><h>With hover message</h>
```
