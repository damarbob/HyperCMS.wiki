This section is intended for developers who want to contribute to, develop for, or simply learn about Hyper CMS.

# System Requirements

## PHP

PHP version 8.1 or newer is required with the following extension enabled:

*   curl
*   fileinfo
*   gd
*   intl
*   mbstring
*   mysqli
*   json

# Differences from Codeigniter 4

Almost anything in Hyper CMS is similar to Codeigniter 4 from top to bottom, as it was built on top of Codeigniter 4. However, its basic concept and configuration have a few important key differences. Apart from that, it's a Codeigniter app.

## Basic Concept

*   Codeigniter 4 supports HMVC (Hierarchical Model View Controller) architecture, and Hyper uses this concept for its Modules and took it further by providing _autoload_ automatically and _bridge_ for its modules.

## Folder Structure

### Additions

*   Cells
*   Entities
*   Hooks
*   Queries
*   Services

## Configs Modification

*   Added Hyper's MODULE\_NAMESPACE and MODULES\_PATH to Constants
*   Modified Autoload to support the Hyper Modules namespace
*   Modified Cors to allow localhost:1000 on non-production environment
*   Modified Events to register the Hyper Modules autoloading event on _pre\_system_
*   Added Hyper config
*   Modified Routes to allow HyperCMS internal routing
*   Modified Services to allow hooks on demand

# Caveats

## Autoloading

*   Modules have their namespaces start with the module name. For example, the Voltic AI module has \\Voltic\\ root namespace name. However, as modules are located inside the app\\ folder, this kind of naming style is not considered to follow PSR-4 by Composer. So, each module should be considered a separate project from Hyper CMS.

## Modules

*   For a good reason, Codeigniter 4 does not combine language files with similar namespaces. For example, app/Languages/en/Test.php will override/be overridden by app/Modules/PagingSystem/Languages/en/Test.php. Therefore, be sure to give it a unique namespace; you can use the module namespace as a prefix, for example, app/Modules/PagingSystem/Languages/en/PagingSystemTest.php.

## Data

*   Heavy-lifting queries as only showing entries, require dozens of lines of SQL.
*   Data might be less organized as Hyper CMS stores entries on one table only.
*   Performance on larger databases might degrade for the above reasons.

