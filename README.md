moodle-local_resort_courses
===========================

[![Moodle Support](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmoodle-an-hochschulen%2Fmoodle-local_resort_courses%2FMOODLE_503_STABLE%2Fversion.php&search=supported%5Cs%2A%3D%5Cs%2A%28%3F%3A%5C%5B%7Carray%5Cs%2A%5C%28%29%5Cs%2A%28%5Cd%290%3F%28%5Cd%2B%29&replace=%241.%242&label=Moodle&color=orange)](#requirements)
[![Moodle Plugin CI](https://github.com/moodle-an-hochschulen/moodle-local_resort_courses/actions/workflows/moodle-plugin-ci.yml/badge.svg?branch=MOODLE_503_STABLE)](https://github.com/moodle-an-hochschulen/moodle-local_resort_courses/actions?query=workflow%3A%22Moodle+Plugin+CI%22+branch%3AMOODLE_503_STABLE)
[![Moodle Marketplace](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fmarketplace.moodle.com%2Fplugins%2Flocal_resort_courses&search=Installations%3A%5Cs%2A%28%5Cd%2B%29&replace=%241%20sites&label=Moodle%20Marketplace&color=orange)](https://marketplace.moodle.com/plugins/local_resort_courses)
[![CAMP](https://camp-registry.org/badge/local_resort_courses.svg)](https://camp-registry.org/plugin/local_resort_courses.html)
[![MDL Shield](https://img.shields.io/endpoint?url=https%3A%2F%2Fmdlshield.com%2Fapi%2Fbadge%2Flocal_resort_courses)](https://mdlshield.com/plugins/local_resort_courses)
[![License GPL-3.0](https://img.shields.io/github/license/moodle-an-hochschulen/moodle-local_resort_courses?color=lightgrey)](https://github.com/moodle-an-hochschulen/moodle-local_resort_courses/blob/main/COPYING.txt)
[![GitHub contributors](https://img.shields.io/github/contributors/moodle-an-hochschulen/moodle-local_resort_courses)](https://github.com/moodle-an-hochschulen/moodle-local_resort_courses/graphs/contributors)

Moodle plugin which sorts a category page automatically as soon as a course has been added or modified


Requirements
------------

This plugin requires Moodle 5.3+


Motivation for this plugin
--------------------------

Moodle core does not take care that Moodle course categories are sorted automatically. There is a sort button on every category page, but this button has to be pushed manually.

This approach makes sense if the course manager really needs to be in control of the sort order, but most of the time pressing the sort button manually after adding or updating a course is a daunting task.

If you want to get rid of this senseless job of pushing the sort button manually, this plugin is for you.


Installation
------------

Install the plugin like any other plugin to folder
/local/resort_courses

See http://docs.moodle.org/en/Installing_plugins for details on installing Moodle plugins


Usage & Settings
----------------

After installing the plugin, it is active and fully working.

As soon as a course has been added or modified in a category, the plugin verifies that the containing category page is automatically sorted just as it would be sorted when you change the sorting filter on the course category management page.

To configure the plugin and its behaviour, please visit:
Site administration -> Courses -> Re-sort courses.

There, you find two sections:

### 1. Sort order

By default, local_resort_courses sorts categories by course full name in ascending order, just as the filter on the course category management page is set by default. By setting the "Sort order" setting to another value, you can control the sort order of the course list.

### 2. Skip categories

By default, local_resort_courses handles re-sort jobs for every category. By selecting one or multiple categories in the "Skip categories" setting, you can define categories which mustn't be sorted automatically and whose sort order can still be controlled manually.

By default, when you select one or multiple categories in the "Skip categories" setting, local_resort_courses skips only the categories which are selected in the preceding setting. By checking the "Skip categories recursively" setting, you can define that local_resort_courses should skip the selected categories and all of their descendant categories when handling re-sort jobs.


Capabilities
------------

This plugin does not add any additional capabilities.


Scheduled Tasks
---------------

This plugin also introduces these additional scheduled tasks:

### \local_resort_courses\task\resort_courses

This task re-sorts all courses in all categories (see below for details).\
By default, the task is disabled.


Message providers
-----------------

This plugin does not add any additional message providers.


Checks API
----------

This plugin does not add any additional checks to the System status page.


CLI tools
---------

This plugin does not provide any additional CLI tools.


Expert settings for config.php
------------------------------

There aren't any expert settings without GUI setting which could be defined in config.php only.


How this plugin works
---------------------

This plugin simply catches the course_created and course_updated events which are fired when a course is created and updates and sorts the course's category automatically. That's it.

Additionally, there is a scheduled task local_resort_courses\task\resort_courses which is disabled by default but which can be enabled to make sure that all categories are sorted properly in any case.

When sorting by course full name or course short name, the plugin sorts naturally and locale-aware, just as Moodle core does. This means that numbers within course names are sorted by their value (for example, "Course 2" before "Course 10") and that HTML tags within course names are ignored.\
However, unlike Moodle core, the plugin sorts by the raw course names and does not apply filters like the multilang filter before sorting. As the sort order is stored once for all users and as the re-sorting is triggered automatically, the result would otherwise depend on the language of the user who happened to trigger the re-sorting.


Backup & Restore
----------------

This plugin does not store any data which is relevant for / included in backup & restore.


Theme support
-------------

This plugin acts behind the scenes, therefore it should work with all Moodle themes.
This plugin is developed and tested on Moodle Core's Boost theme.
It should also work with Boost child themes, including Moodle Core's Classic theme. However, we can't support any other theme than Boost.


Plugin repositories
-------------------

This plugin is published and regularly updated in the Moodle plugins repository:
https://marketplace.moodle.com/plugins/local_resort_courses

The latest development version can be found on Github:
https://github.com/moodle-an-hochschulen/moodle-local_resort_courses


Deployment recommendations
--------------------------

Please use only the tagged releases of this plugin on your productive Moodle sites. In the Git repository, each official release has a corresponding tag.

The branches of the Git repository, namely main and the MOODLE_xxx_STABLE branches, contain the ongoing development of this plugin. We do our best to keep them in a working and production-ready state, but a commit on these branches may not have passed all automated tests yet or a backported change may contain glitches which have not been spotted yet and which need further fixing. In very rare cases, the history of a branch may even be rewritten by a force-push, which may break your deployment if you simply pull a branch.

If you deploy a tagged release instead, you can be sure that all automated tests have passed and that you deploy exactly the releases which we consider stable.


Bug and problem reports / Support requests
------------------------------------------

This plugin is carefully developed and thoroughly tested, but bugs and problems can always appear.

Please report bugs and problems on Github:
https://github.com/moodle-an-hochschulen/moodle-local_resort_courses/issues

We will do our best to solve your problems, but please note that due to limited resources we can't always provide per-case support.


Security issues
---------------

Security issues are handled in a separate process and must not be reported as public issues. Please see the file SECURITY.md of this plugin for details.


Feature proposals
-----------------

Due to limited resources, the functionality of this plugin is primarily implemented for our own local needs and published as-is to the community. We are aware that members of the community will have other needs and would love to see them solved by this plugin.

Please issue feature proposals on Github:
https://github.com/moodle-an-hochschulen/moodle-local_resort_courses/issues

Please create pull requests on Github:
https://github.com/moodle-an-hochschulen/moodle-local_resort_courses/pulls

We are always interested to read about your feature proposals or even get a pull request from you, but please accept that we can handle your issues only as feature _proposals_ and not as feature _requests_.


Moodle release support
----------------------

Due to limited resources, this plugin is only maintained for the most recent major release of Moodle as well as the most recent LTS release of Moodle. Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.

Apart from these maintained releases, previous versions of this plugin which work in legacy major releases of Moodle are still available as-is without any further updates. The only exception are security fixes, which are backported to more Moodle releases. Please see the file SECURITY.md of this plugin for details.

There may be several weeks after a new major release of Moodle has been published until we can do a compatibility check and fix problems if necessary. If you encounter problems with a new major release of Moodle - or can confirm that this plugin still works with a new major release - please let us know on Github.

If you are running a legacy version of Moodle, but want or need to run the latest version of this plugin, you can get the latest version of the plugin, remove the line starting with $plugin->requires from version.php and use this latest plugin version then on your legacy Moodle. However, please note that you will run this setup completely at your own risk. We can't support this approach in any way and there is an undeniable risk for erratic behavior.


PHP support
-----------

This plugin is developed and primarily tested on the latest PHP version which is supported by the underlying Moodle core release.
In addition, it is automatically tested by Moodle Plugin CI on the older PHP versions which are supported by this Moodle core release.

If you are interested in the details, please have a look at the PHP versions which are tested for each Moodle core release:
https://github.com/moodle-an-hochschulen/moodle-workflows/blob/main/.github/workflows/moodle-plugin-ci.matrix/matrix.json


Upgrading from previous versions
--------------------------------

This plugin should be updatable in a straightforward way, updating from one arbitrary release to another subsequent arbitrary release.

We try to avoid breaking changes as possible. But if they cannot be avoided, they are mentioned in the CHANGES.md files. Thus, please read that file thoroughly when updating the plugin.


Translating this plugin
-----------------------

This Moodle plugin is shipped with an english language pack only. All translations into other languages must be managed through AMOS (https://lang.moodle.org) by what they will become part of Moodle's official language pack.

As the plugin creator, we manage the translation into german for our own local needs on AMOS. Please contribute your translation into all other languages in AMOS where they will be reviewed by the official language pack maintainers for Moodle.


Browser support
---------------

This plugin is mainly developed and tested on Firefox and automatically tested on Chrome.
However, it is expected to work with all browsers which are supported by Moodle core.

If spot any glitch in a particular browser, please raise a ticket on Github with screenshots and steps to reproduce.


Dark mode support
-----------------

This plugin is primarily developed on Moodle Core's light mode.
However, we do spot checks in dark mode as well and try to make sure that the Moodle user experience in dark mode is not impeded by this plugin.

If spot any glitch in dark mode which is caused by this plugin, please raise a ticket on Github with screenshots and steps to reproduce.


Right-to-left support
---------------------

This plugin has not been tested with Moodle's support for right-to-left (RTL) languages.
If you want to use this plugin with a RTL language and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Moodle Workplace™ support
-------------------------

This plugin has not been tested on [Moodle Workplace™](https://moodle.com/products/workplace).
If you want to use this plugin on Moodle Workplace™ and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Maintainers
-----------

The plugin is maintained by\
Moodle an Hochschulen e.V.


Copyright
---------

The copyright of this plugin is held by\
Moodle an Hochschulen e.V.

Individual copyrights of individual developers are tracked in PHPDoc comments and Git commits.


Initial copyright
-----------------

This plugin was initially built, maintained and published by\
Ulm University\
Communication and Information Centre (kiz)\
Alexander Bias

It was contributed to the Moodle an Hochschulen e.V. plugin catalogue in 2022.


Use of AI coding tools
----------------------

We would like to state that AI coding tools are used in the development and maintenance of this plugin. Their work is not necessarily marked as such, neither in the code nor in the Git commit messages or in the authorship of the Git commits.

However, all code changes, including code which was created or modified by AI coding tools, are reviewed by a human plugin maintainer.


License
-------

This plugin is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This plugin is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

The full text of the license is shipped with this plugin in the file COPYING.txt and is also available on https://www.gnu.org/licenses/gpl-3.0.html.
