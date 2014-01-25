Introduction
There are three main goals for a mod:

Add a new page or completely replace an existing one
Add a new option replace and existing one on particular pages
Alter the board's functioning
This page covers the basics you need to achieve each of these goals. The basic mods included with EDK give more examples on how to create mods.

Replacing a page or adding a new one
Replacing a page or adding a new is as simple as adding a php file with the same name in your mod's directory. e.g. Create a directory under mod/ named "new_mod". Create a file in it named "home.php" and add these contents:

<?php
echo "This is a replacement home page";
Activate your mod from your board's admin panel. Browse to your killboard's home page and you will see your replacement. (If you don't, make sure to disable page caching so that you can see your work.)

Replacing a page is usually inadvisable as it is now up to your to keep up to date with EDK's advancements if you want to have the same functionality. You may be better off replacing just a part of the page.

Replacing or adding a new section on a page
Changing a part of a page is more complex than replacing the entire page, but simple once you have the hang of it. The first step in creating a page in EDK is to create a list of page elements. EDK then goes through this list and adds each element in turn to the page. What you will be doing is inserting a new item in the list.

When the page is built it sends a message to the event handler announcing it is about to assemble the page. To add your new section to a page we first add a hook in the event handler for the page you need. When the assembly event is announced your new code will be called.

The initialisation code you need to set this up goes into a file called 'init.php' inside your mod's directory. The essential code you need is the event registry, and the code to be called. e.g. Disable the new_mod from the previous section, if it's still active. Create a directory under mod/ named "new_mod2". Create a file in it named "init.php" and add these contents:

<?php
event::register("home_context_assembling", "newmod2::addMenu");
event::register("home_assembling", "newmod2::addView");

class newmod2
{
        public static function addMenu(&$object)
        {
                $object->addMenuItem("caption","New Mod!");
                $object->addMenuItem("link", "New View",
                        "?a=home&amp;view=newmod2");
        }
        public static function addView(&$object)
        {
                $object->addView('newmod2', "newmod2::newstuff2");
        }
        public static function newstuff2(&$object)
        {
                return "<h1>New stuff!</h1>";
        }
}
We've added two features to the home page. First is our own section in the menu with a link to our new stuff. Second is a new view that replaces the table of kills.

As before, activate your new mod from your board's admin panel. Browse to your killboard's home page and you will see the new menu. (If you don't, make sure to disable page caching so that you can see your changes.)

You should now see a new entry in the menu on the home page. Click on it to see the new feature.

Alter the board's functioning
Sometimes you want to change the way the board does something behind the scenes. You can't simply replace a page or add a new section as your changes affect the core code used by any page. What you need to do is either replace parts of the core code completely or insert your own code where needed.

There are two features that you might use. First is to replace a core class with your own. Second is to use the event handler to call your code when needed.

Replacing core classes
Replacing a core class, assuming it hasn't already loaded, is easily accomplished. The hard part is making sure nothing outside your mod breaks, and that you keep up with changes to the core.

To demonstrate replacing classes we're going to create a debug class that will tell us what tried to create a Killlist.

Disable the new_mod and new_mod2 from the previous sections, if they're still active. Create a directory under mod/ named "new_mod3". Create a file in it named "init.php" and add these contents:

<?php
edkloader::register('Killlist', dirname(__FILE__).'/class.killlist.php');
Now create the file "class.killlist.php"

<?php

class KillList
{
        public function KillList()
        {
                trigger_error("new Killlist created", E_USER_ERROR);
                die("DONE");
        }
}
Adding hooks to the event handler
Rather than just replacing classes, we can call our new code whenever the correct event is triggered. Say we want to change the name of every page title on every page by prefixing it with "Public - ". To do this we add a hook in to the title creation event and change the title. We next want to classify every kill in the last year, but only while this mod is active.

As before, we'll put our code into the new_mod4 mod. Deactivate the previous demonstration mods if they're active. Create the mod/new_mod4 directory and put this into init.php inside it.

<?php

event::register("page_assembleheader", "newmod4::publicHeader");
config::put('kill_classified', 365*24);

class newmod4
{
        public function publicHeader(&$page)
        {
                $page->setTitle("Public - ".$page->getTitle());
        }
}
The event we registered for resets the page title when the page is assembled. We then put our new value for the classified period into the config. Note that 'put' is not the same as 'set'. 'put' variables are not stored permanently.