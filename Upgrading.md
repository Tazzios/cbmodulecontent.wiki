# Upgrading

The module and the plugin keep their element names. Installing the package over `mod_cblistmodule` 3.6 and the cbprofile plugin 1.6 upgrades them in place. Module instances, plugin settings and own layouts in `tmpl` are kept.

## Name change in 5.1.1
The package was called "CB module & content" and is now called "CB Lists & Profiles", the module "Community Builder list module" is now called "Community Builder list". The names of the extensions (`pkg_cbmodulecontent`, `mod_cblistmodule`) are the same, so nothing changes for existing sites: modules, plugin settings and updates keep working.

## What changes in 5.0.1
- User data is always escaped in the module and the plugin: HTML in a CB field is shown as text. Only a CB editor field keeps its HTML, without scripts and dangerous links.
- Own layouts of the plugin that escape the data themselves will escape it twice.
- `[tags]` in user data are no longer replaced, only in the template and the rules.
- The debug query is only shown to Super Users.
- A CB list with an unknown field or operator in a filter shows no users.
- Number of users 0 in the module shows all users of the list.
- New tags `[profile_url]` and `[site_url]` in the module template and rules.

See the [changelog](https://github.com/Tazzios/cbmodulecontent/blob/main/changelog.md) for everything.
