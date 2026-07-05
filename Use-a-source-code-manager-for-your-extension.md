# Use a source code manager (SCM)

It is highly recommended to use a SCM when you create and maintain a
plugin. Piwigo.org extensions manager and translation manager are both
compatible with Subversion (SVN) and Github. Piwigo.org also provides an
SVN repository where your extension is welcomed.

## PEM (plugins repository)

#### Configure your Git or SVN repository

Go to [your page](http://piwigo.org/ext/my.php) and select your plugin,
then click on the SCM icon
![](http://piwigo.org/ext/template/images/scm.png).

Select Git or SVN and set the **URL** to the root URL of your repository:

- example on Github `https://github.com/Piwigo/ContactForm`
- example on GitLab: `https://gitlab.com/yourname/ContactForm`
- example on Piwigo.org SVN `http://piwigo.org/svn/extensions/ContactForm`

For **GitHub** and **Piwigo.org SVN** you can leave the remaining fields at their defaults. For **GitLab** (or another generic Git host), check the two archive fields, because GitLab names its tag archives differently:

- **Archive root directory** — the destination folder name PEM should use, i.e. your plugin's ID (e.g. `ContactForm`). This field accepts letters, digits and underscores only. PEM strips the wrapper folder GitLab puts inside the downloaded archive (e.g. `ContactForm-v1.0/`) and uses this value instead. It **must** match your plugin's install-folder ID.
- **Archive name** — the filename pattern of the archive to download, with `%` standing in for the version number. If your tags are prefixed with `v` (e.g. `v1.0`), this must be `ContactForm-v%.zip` so the `v` lines up with the tag.

Validate. You should see the correct GitHub / GitLab / SVN information in the bottom block; if not, double check the form — especially the two fields above.

#### Release a new revision from your SCM

When you release a new revision of your extension, you can let PEM do it
directly from your SCM. PEM will automatically extract files, add
release info, replace the version number in your source code. PEM can
also detect the new languages!

If you use Git, you will be able to choose a specific branch. If you use
SVN, you will be able to choose a specific SVN revision.

## Lexiglot (translation platform)

If you want to benefit from the work of the active Piwigo translation
team, your plugin can be added in [Piwigo
Translate](http://piwigo.org/translate). You can simply ask us on
[Contact page](http://piwigo.org/contact) or we may directly contact you
about your plugin!

If your plugin is using Piwigo.org SVN, we manage the commit access. If
you're on Github, here is what you have to do:

#### Authorize user

As on SVN we use a single user to push translations to all plugins, this
user is
[Piwigo-TranslationTeam](https://github.com/Piwigo-TranslationTeam). You
must give push access to the user on your repo.

To do so, on your repository page, go to **Settings / Collaborators**
and add **Piwigo-TranslationTeam**.

#### Notify us

We need to configure Lexiglot to use your Github repository. Contact us
on [Contact page](http://piwigo.org/contact) to tell us what is the
location of your plugin.

By default all commits are pushed to the `master` branch, you can tell
us if you want translations to be pushed to any other branch (the branch
must already exists).

We decided to not use pull-requests because it's a bit more complicated
to implement and we don't want to spam you with a bunch of PR every week
(the translation team is very active !).