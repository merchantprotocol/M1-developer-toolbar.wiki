### Brief

A number of our customers are having issues installing and uninstalling our modules. Most of the time their website was not ready for a module to be installed. This could have been caused by the compiler being on, or cache being on, or having an incompatible module enabled. After much frustration some users find that the uninstall process is also cumbersome. Our module alters the native database tables with enhanced columns, therefore uninstall sql scripts need to be run. These problems need to be solved with this diagnostics tool.

Our goal is simple, create a wizard interface for users that will verify that their store is ready for a new module to be installed. If an installation has issues this tool should be capable of determining which database alterations are missing and be capable of fixing the database. Lastly, if the user wishes to uninstall a module our interface should be capable of running the associated uninstall sql commands to clean up the database.

### Resources
 - I’m happy to hop on a call and go over any of this if you’d like.
 - If you get stuck on anything, or need to know where to find something you can always post a comment in the chatroom.
 - Let me know if you need access to any additional resources.


### Install Wizard Requirements

- We need an installation wizard
    - Step one should check that the users server has all of the requirements for Magento
    - Step two should check that the users store is ready for a module to be installed. (correct permissions, cache off, compiler off, etc..)
    - Step three should let the user select the zip file that they've received from us and then install that module.
 - We need an installation diagnostics tool
    - This tool should check to see which modules are installed and verify that all files exist.
    - This tool should check to make sure that all database alterations and additions exist.
    - This tool should pull from the module conflicts and alert the user if any rewrites need to be fixed.
 - We need an uninstall diagnostics tool
    - This tool will check to make sure that the store is ready for a module to be uninstalled. (correct permissions, cache off, compiler off, etc..)
    - This tool should let the user select one of our modules to be uninstalled.
    - This tool should check to make sure that all files were removed properly
    - This tool should check to make sure that all sql commands in the uninstall script have been run and that the database does not remain altered by the module.

### Roadmap

The module that we need to focus on first is our Warehouse module. The structure should be capable of accepting any number of modules that we may wish to add. This tool should carry with it the uninstall sql files for the warehouse module initially and be capable for us to add sql scripts for other modules as we need to add them.

### Procedures

Throughout this process you should be posting commits to the repo, providing feedback on the issues and adding data to the wiki as necessary. Branch the repository as per our scrum procedures before you begin doing anything to the code. Use the Git Issues to communicate your deliverables and don't forget to communicate over slack as well.

There is no deadline for this project, but I encourage you to communicate early and often (not just when you’ve got something that’s pixel perfect).
