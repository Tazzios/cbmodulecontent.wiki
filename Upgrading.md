# Upgrading

The module and the plugin keep their element names. Installing the package over `mod_cblistmodule` 3.6 and the cbprofile plugin 1.6 upgrades them in place. Module instances, plugin settings and own layouts in `tmpl` are kept.

## What changes in 5.0.0
- **Escape user data** is on by default in the module and the plugin. HTML in a CB field (for example an editor field) is shown as text. Turn it off only if you trust the users.
- Own layouts of the plugin that escape the data themselves will escape it twice.
- `[tags]` in user data are no longer replaced, only in the template and the rules.
- The debug query is only shown to Super Users.
- A CB list with an unknown field or operator in a filter shows no users.
- Number of users 0 in the module shows all users of the list.
- New tags `[profile_url]` and `[site_url]` in the module template and rules.

See the [changelog](https://github.com/Tazzios/cbmodulecontent/blob/main/changelog.md) for everything.
