We're using https://www.drupal.org/project/config_installer to create a dev site based on main config in the repo since https://www.drupal.org/node/1613424 (Allow a site to be installed from existing configuration) is not ready yet

Using Configuration Split to have dev-only configuration in Drupal 8
https://www.advomatic.com/blog/using-configuration-split-to-have-dev-only-configuration-in-drupal-8

Git workflow for managing Drupal 8 configuration
http://nuvole.org/blog/2014/aug/20/git-workflow-managing-drupal-8-configuration

Workflow using the Drupal UI to export from dev and upload to live
https://www.drupal.org/node/2416545

Configuration Read-only mode module to prevent config changes to production
https://www.drupal.org/project/config_readonly

Exclude config from configuration management in Drupal 8 
http://geertvd.github.io/post/exclude-config-from-cmi-in-d8/

Advanced Drupal 8 Configuration Management (CMI) Workflows
https://blog.liip.ch/archive/2017/04/07/advanced-drupal-8-cmi-workflows.html


##Environment specific config files

`git update-index --assume-unchanged [<file> ...]`

List all the files that are flagged:

`git ls-files -v | grep '^[[:lower:]]'`
