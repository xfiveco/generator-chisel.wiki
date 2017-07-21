# Initial Setup
The initial setup is common for the both workflows. Once you are done with it, continue with the pull or the push workflow setup.

## Create project at Getfives
1. Create new _Chisel WordPress with Frontend_ project
1. `git clone` repository
## Setup Chisel project locally
1. Run `yo chisel` to setup project locally
1. Select _WordPress with Front-end_
1. Choose plugins _WP Sync DB_ and _WP Sync DB Media File Addon_
1. Commit & push

# Pull Workflow Setup
The pull workflow is recommended workflow and it assumes that all DB updates are done in WP admin on x5view.co and pulled to local database. This allows more developers to work on the same project without overriding their updates.

## Setup WordPress site at x5view.co
1. Go to the project site at x5view.co
1. Install WordPress. Enter the site details, use _**https**://your-project-url.x5view.co/_ as the site address
1. Login to WordPress admin and activate plugins _WP Sync DB_ and _WP Sync DB Media File Addon_
1. Go to _Tools / Migrate DB / Settings_
1. Check _Accept **pull** requests allow this database to be exported and downloaded_

## Set up local WordPress site
1. Login to WordPress admin of your local project
1. Click on **Pull** _Replace this site's db with remote db_
1. Copy connection info from the x5view.co site
1. Enter Username & Password of the site
1. In the _Find & Replace_ section set up the _**https**://your-project-url.x5view.co/_ to be replaced with  _**http**://your-project-url.dev/_ (not _localhost:3000_)
1. Check _Save Migration Profile_
1. Click _Migrate DB & Save_

Make sure you make all content updates in WordPress admin on x5view.co first (add custom fields, upload plugins, change content etc.) and then pull the database using Migrate DB plugin to your local setup. Make sure you and the other developer are communicating frequently to ensure you are working on separate tasks to not overwrite each other's changes.

Note: After migration is done, you might be logged of from your local WP admin. This is normal.

# Push Workflow Setup
If you are the only developer on the project you can do DB updates in WP admin in your local version and push to x5view.co database. Ensure that you switch to pull workflow to avoid DB overrides if other developer joins the project.

## Setup WordPress site at x5view.co
1. Go to the project site at x5view.co
1. Install WordPress. Enter the site details (they will be overridden with your local database later).
1. Login to WordPress admin and activate plugins _WP Sync DB_ and _WP Sync DB Media File Addon_
1. Go to _Tools / Migrate DB / Settings_
1. Set _Accept **push** requests allow this database to be overwritten_

## Set up local WordPress site
1. Login to WordPress admin of your local project
1. Go to _Tools / Migrate DB_
1. Click on **Push** _Replace remote db with this site's db_
1. Copy connection info from the x5view.co site
1. Enter Username & Password of the site
1. In the _Find & Replace_ section set up _**http**://your-project-url.dev/_ (not _localhost:3000_) to be replaced with the _**https**://your-project-url.x5view.co/_
1. Check _Save Migration Profile_
1. Click _Migrate DB & Save_