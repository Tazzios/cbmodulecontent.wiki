# Content plugin

## Description
This plugin allows you to show a CB profile in the content

## Features

- show multiple user in the order that you want
- Resize picture
- Select a CB userlist to show
- change order or randomize
- set number of users to show
- show by username or email address
- create own template with every field you want

You can create an editor button with my [Universal-buttons](https://github.com/Tazzios/Universal-buttons) plugin. 

### Examples
[Demo website](https://famrodenburg.net/demo/)

![Profiles by list name](https://raw.githubusercontent.com/Tazzios/cbmodulecontent/main/docs/content%20example.png)

![Profile in text](https://raw.githubusercontent.com/Tazzios/cbmodulecontent/main/docs/content%20example1.png)

![Float right](https://raw.githubusercontent.com/Tazzios/cbmodulecontent/main/docs/content%20example2.png)

Show CB userlist with id5 in the layout div-avatar
>{cbprofile cblistid=5 layout=div-avatar}

Show 5 users of the CB userlist with the listname: te st 
>{cbprofile cblistname="te st" top=5}

Show CB userlist with the listname: te st ordered desc on registerdate
>{cbprofile cblistname="te st" orderby=registerdate order=desc}

Show the user with username Bert and admin in random order 
>{cbprofile username=Bert|admin order=random}

Show the user with following email addressses 
>{cbprofile email="bert@example.com|admin@example.com"}

Show the user with username admin and Bert with avatar resized to 20
>{cbprofile username=admin|Bert imagewidth=20 imageheight=20}

Show users with a space in the username, use quotes around all names
>{cbprofile username="Jan Jansen|Bert"}

Show user with username admin with a small picture and layout intext.
>{cbprofile username=admin imagewidth=20 imageheight=20 layout=text-default intext=true } 


### Parameters

Use one of these parameters to get an user selection
>username=[username]  
>cblistname="[listname]"  
>cblistid=[number]  
>email="[email]"

If you want to change the default list order or even randomize 
>order=[asc|desc|random] orderby=[fieldname]

Show a maximum number of users
>top=[number]
 
Use an other layout then the default set in the plugin configuration.
>layout=[div-avatar|text-avatar|div-default|text-default]

By default the userprofiles are placed in an fullwidth dynamic grid. With float left/right the text will be around the image and with none the userprofile will be shown on the left side with text around it.
>float=[left|none|right]

avoid that the content plugin gets an div, necessary to show a user profile in a text.
>intext=[true]

Limit the avatar size
>imagewidth=[number]
>imageheight=[number]


### templates:

The user data in $userprofile is already escaped, do not escape it again. Only a CB editor field contains HTML, without scripts and dangerous links; do not put it inside an HTML attribute.

You can create your own templates and place them in the 'tmpl' folder.
To use the template you can set a layout=[filename] parameter or set the template as the default in the configuration.
Do not edit the existing ones! Your changes will be overwritten when the plugin gets updated.




