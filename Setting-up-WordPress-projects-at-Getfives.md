# Initial Setup

## Create project at Getfives
1. Create new _Chisel WordPress with Frontend_ project
1. `git clone` repository
## Setup Chisel project locally
1. Run `yo chisel` to setup project locally
1. Select _WordPress with Front-end_
1. Choose plugins _WP Sync DB_ and _WP Sync DB Media File Addon_
1. Commit & push

# Pull Workflow
The following setup assumes that all DB updates are done in WP admin on x5view.co and pulled to local database. This allows more developers to work on the same project without overriding their updates.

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
1. In the _Find & Replace_ section set up the _**https**://your-project-url.x5view.co/_ to be replaced with  _**http**://your-project-url.dev/_ (not localhost:3000)
1. Check _Save Migration Profile_
1. Click _Migrate DB & Save_

# Push Workflow



