This block provides access to CMS volumes stored in the local/cms plugin. 

You can use several blocks to expose distinct volumes of documentation.

see the local/cms Readme.txt for full summary of Moodle CMS embedded plugin

## Requirements

this plugin needs the local_cms plugin to be installed

## installation

Deploy the plugin into the "blocks" folder of Moodle
Run the Administration -> Notifications to complete installation

## Quick start



Add a CMS Navigation block to the Home page

Configure the block using a two step procedure :



* First create a volume and some pages in the volume

* Secondly setup again the block giving a front block title and attaching the block to a volume.

=============== 2025011400 (X.X.0002) :

Coding style: the PSR12 operator spacing rules are now disabled at the top of the PHP files, as string concatenations are
written without spaces. No functional change.
Coding style: the header docblock of the PHP files is now followed by a single blank line.
Coding style: useless MOODLE_INTERNAL checks are removed from the PHP files that only declare a class.

=============== 2025011400 (X.X.0003) :

Security: the block configuration is now decoded with unserialize_object(), so that no other class than stdClass can be
instantiated from the stored data.

=============== 2025011400 (X.X.0004) :

Coding style: phpcs and phpmd fixes (docblocks, short arrays, language strings order, unused variables...). No
functional change.

=============== 2025011400 (X.X.0005) :

Coding style: multi-line calls, class braces, control structures and switch cases now follow the PSR12 rules. No
functional change.
