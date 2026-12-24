# Publishing an extension on PEM

## License

A Piwigo plugin depends on Piwigo core. It relies on Piwigo core functions and is considered as a "derivative work" which implies being released under a GPLv2 compatible license. For example GPLv2 (obviously) or MIT.

Even if you don't publish your plugin on PEM, please understand that your Piwigo must still be compatible with GPLv2 license. If you create a plugin for a client of yours, you have to publish is under a GPL-compatible license.

## Security and code review

[You are responsible for the code you publish](https://github.com/Piwigo/Piwigo/wiki/Coding-guidelines#you-are-responsible-for-your-code), whatever the tool you used to write it. Please also read [[Security and coding]].

An extension published on piwigo.org must contain all the code it executes. This is what allows us to review extensions and lets users know what they install.

**Allowed:** downloading or using external resources that are pure data (images, map tiles, JSON, CSV files, etc.) and calling external APIs. Please mention in the extension description which external services are contacted and why.

**Forbidden:** downloading or loading code to be executed, on the server or in the browser. This includes:

- downloading PHP, JavaScript, WebAssembly or Smarty templates and running them (`include`, `require`, `eval`, etc.);
- loading JavaScript libraries from a CDN or a third-party server instead of bundling them in the extension. The only exception is the official script of an external service that can only be loaded from its provider (e.g. a maps or captcha API);
- fetching "data" that is actually interpreted as instructions (a list of commands, `unserialize()` on remote content, etc.).

Code must be readable: obfuscated code is not accepted.

An extension that breaks these rules will be considered malicious, whatever the intent, and removed from piwigo.org. If in doubt, [ask us](https://piwigo.org/contact) before publishing.

## One extension, one directory

In Piwigo, the directory name is the identity of an extension. An extension must have its own directory and its own name: it must never be distributed as a replacement for the files of another extension.

This applies to:

- forks: if you publish a modified version of someone else's extension, give it a new name and a new directory;
- "Pro" or extended editions, even if you are the author of both editions, and even if the other edition is distributed outside piwigo.org.

Administrators must be able to know which code is running on their Piwigo and where it comes from. It also prevents an update from piwigo.org from overwriting the other edition. Reusing the configuration of the other extension is fine.

## Actual publishing

Once you extension is ready you can publish it via the <a href="https://piwigo.org/ext/" target="blank"> Piwigo extension manager</a> (PEM).

Either create an account or login. On your user page, accesible via clicking on your username in the menu you need to add an extension with a name and a category

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/423febdc-fbb8-4e9a-893e-86e46744663d" />

<img width="700" height="auto" alt="Screenshot 2026-04-28 095857" src="https://github.com/user-attachments/assets/f9f204a2-68bf-44e7-a2c4-07f5ed76fa0c" />

<br><br>

The success message contains a link directly to the extension page. 

On this page you can edit all information relative to the extension (image, description, authos ...) These are accessible via the edit mode switch at the top of the page.

To be able to publish the extension a revision is needed. Before adding a revsion you need to add the svn/git configuration. We strongly suggest having the extension in a github repository. 

<img width="700" height="auto" alt="Screenshot 2026-04-28 100511" src="https://github.com/user-attachments/assets/e9f6d648-00f2-48b2-9d2d-fe4fb355f560" />

Once saved some other svn/git settings are automaticlaly filled. There should be no need to changes these settings. The only one that could be modified is the Archive root directory which should be the ID of the plugin defined in main.inc.php of the plugin code

<img width="700" height="auto" alt="Screenshot 2026-04-28 100710" src="https://github.com/user-attachments/assets/9e71ad04-bec5-45e8-9015-7333d609f846" />

<br><br>

The next step is to add a revision

<img width="700" height="auto" alt="Screenshot 2026-04-28 102013" src="https://github.com/user-attachments/assets/ec2e0d76-c55a-409a-843c-dc298a576024" />

Except for a few plugins, the plugins versions should be name using the current version of piwigo followed by alphabetical letters for each new version. With each new Piwigo version the main number of the extension version should also change. For example: 16.a, 16.b, 17.a, 17.b, 17.c, 18.a ...etc

<img width="700" height="auto" alt="Screenshot 2026-04-28 101030" src="https://github.com/user-attachments/assets/b5d6d511-1a6b-4fa8-9d8d-63f1f9ddc235" />

Once at least one revision exists the extension is published and any Piwigo user can add it to their Piwigo via the administration interface.