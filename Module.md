# Module

## Description
The purpose of this module is to present a Community Builder list of Users with a custom presentation-template with the possibility of using/presenting all user fields from CB and Joomla.
This is a fork of https://github.com/magnushasselquist/hqcblistmodule

You can also find it on joomla: https://extensions.joomla.org/extension/extension-specific/community-builder-extensions/community-builder-list/

## Examples
[Demo website](https://famrodenburg.net/demo/)  
Example of presentation in front-end:  
![Example](https://raw.githubusercontent.com/Tazzios/cbmodulecontent/main/docs/module%20example.png)

![Example with text](https://raw.githubusercontent.com/Tazzios/cbmodulecontent/main/docs/Module-example2.png)

Back-end configuration:
![Configuration](https://raw.githubusercontent.com/Tazzios/cbmodulecontent/main/docs/module%20config.png)

## Configuration  
The only mandatory configuration for the module is selecting a CB list to show the users from. all other settings have default options which you can change.

### template examples:
``` html
<div class="yourclasstostyle"><p>[firstname] [lastname]<br/>[cb_yourfiled]</p></div>
<div class="yourclasstostyle">[avatar]<br /> <a href="cb-profile/[user_id]">[Name]</a>
<div class="role"><a href="departmens/[cb_department]">[cb_department]</a>,[cb_role]</div>
```
### tags
Besides the CB fields you can use [id], [user_id], [profile_url] (link to the CB profile) and [site_url].
Tags in user data are not replaced.

### user data
HTML in user data is shown as text. Only a CB editor field keeps its HTML, without scripts and dangerous links.
Do not put an editor field inside an HTML attribute (like alt="[cb_about]").

### rule examples;
A basic set of rules will be created when creating the module.
When creating custom tags make sure the tags that you are using within always have a value. For example see the avatar rule and show_avatar rule.
  
You can also show fields only to specific users. 
For existing database fields like cb_example you can also create a rule to set authorisation on by creating the following rule:
tag name:  cb_example
access level: to what you want
htmlcode to replace tag with: [cb_example]

### other settings
- **Number of users to show**: 0 shows all users of the list.
- **Text above and below the list**: the output of the module goes through the content plugins, so tags like `{cbprofile ...}` work here and in the template. Tags that users put in their own profile are not processed.
- **Debug**: shows the query, only to Super Users.
