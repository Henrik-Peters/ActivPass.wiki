## Editor
When you click on a password entry, the editor opens to edit entries. The
same editor is used to create new password entries. The name of the entry
is defined in the name field. Names in a container must be unique, because
they are also used as identifiers.

[[https://raw.githubusercontent.com/wiki/Henrik-Peters/ActivPass/images/entry-editor.svg|width=900px]]

The content of each text box can be copied to the clipboard using the
"Copy to clipboard" buttons in the right area of the text box. The password
star masquerade can also be shown or hidden. Access to the password generator
is possible via the lightning icon. In the password generator, a generated
password can then be transferred directly into the editor. A password entry
contains the following attributes:

* Name
* Username
* Url _(optional)_
* Password
* Notes _(optional)_

All container data is encrypted, which means that you can also store sensitive
information in the notes. However, the password field has the advantage of not
displaying the plaintext value in the user interface when using the editor.

## Entry preview
In the container view, a preview is displayed for each password entry. Click on
the entry to open the editor for this element. In addition, a right-click on the
preview box opens a context menu with further options. In the context menu some
values like username or password can be copied directly to the clipboard without
opening the editor. In addition, entries can be deleted from the container.

[[https://raw.githubusercontent.com/wiki/Henrik-Peters/ActivPass/images/entry-overview.svg|width=500px]]

> ℹ️ **Use CTRL+C while hovering over an entry preview to copy the password to the clipboard**:
This is the fastest way to copy