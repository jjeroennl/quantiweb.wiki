In this tutorial we're going to make a own plugin. It is going to be a galary plugin.

~~In this tutorial we are asuming you are using PHP 5.5 or higher.~~

_As Quantiweb is still in heavy development this file might change in the future!_

###Let's start!
To start making your plugin, you need to create a folder. Navigate to your Quantiweb folder and click on the folder 'plugins'. Here you need to create a folder. In this example we're calling it "mygalery". In this folder you need to add 3 files.
info.txt, image.png and index.php (all lowercase!).

####info.txt
In the info file you need to type this:
```
DESC: A short description of your plugin.
AUTHOR: Your name
WEBSITE: Your website
VERSION: A version number. Lets say 1.0
BASE: The Quantiweb version you are targeting your plugin for.
```

####image.png
Image.png contains a logo of your plugin.

####index.php
This is where your plugin houses. The first thing you want to do here is inserting system_check() which makes your php code non-executable if executed from a wrong location.

``` php
<?php
  system_check();
?>
```

**You now have a function plugin! You can activate and deactivate it in the Plugin tab of the admin enviroment!**

###Lets make it do something!
Lets start by adding our own content type called "picture". In order to do this we need to create a installation function This function is ALWAYS **the name of your plugin** _ install(). Add this under the system_check() function:
``` php
  function mygalery_install(){
    content_create_type("picture", null, 1);
  }
```
This will create a content type called picture, with no additional functions (null), And we want a menuitem to show.

We also want a page in the admin area. This can be done with the function admin_addpage. Add to your install function this line:
``` php
  admin_addpage("Galery", "mygalery_admin");
```
This will add a item "Galery" which onclick, will return the function "mygalery_admin".

Your file will now look like this:
``` php
<?php
  system_check();
  function mygalery_install(){
    content_create_type("picture", null, 1, 1);
    admin_addpage("Galery", "mygalery_admin");
  }
?>
```
But, as you might have noticed, when you activate your plugin there will be no menuitem shown in the menu. This is because we do not have created the function mygalery_admin() yet. Lets create that function now. Add this function above the "?>".

``` php
  function mygalery_admin(){
    echo "Hello World";
  }
```

If everything is correct "Galery" will now be shown in the menu and when clicked, it will show "Hello world".

###Add a picture to your galery.
But our plugin doesn't show any pictures yet! Lets fix that!
First, remove the ``` echo "Hello World"; ``` line.
To keep the plugin nice and clean, we recommend to create a second file, mygalery_admin.php.

Change your admin function (still in index.php!) to this:
``` php
  function mygalery_admin(){
    include 'mygalery_admin.php';
  }
```

Now open mygalery_admin.php.

type the following:
``` php
<?php
  system_check();
?>
<form method="post">
  <input type="text" name="picture">
  <input type="submit">
</form>
```

This will create a form where you can copy and paste a url of a image. But when you click on submit nothing will happen.
Add under system_check this code:
``` php
if(isset($_POST['picture'])){
  $url = '<img src="' . $_POST['picture'] . '">';
  content_add("", $url, system_currentuser(), 1, content_get_type("picture"));

  echo '<font color="green">Your photo is succesfully added!</font>';
}
```

You are now able to add photo's to your website. The images will be displayed on a serperate page.

Your mygalery_admin.php should look like this:
``` php
<?php
  system_check();
  if(isset($_POST['picture'])){
    $url = '<img src="' . $_POST['picture'] . '">';
    content_add("", $url, system_currentuser(), 1, content_get_type("picture"));

    echo '<font color="green">Your photo if succesfully added!</font>';
  }
?>
<form method="post">
  <input type="text" name="picture">
  <input type="submit">
</form>
```
