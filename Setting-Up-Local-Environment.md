
1. Install lando: https://docs.lando.dev/basics/installation.html

   a. For windows, setup WSL2 Ubuntu and follow https://docs.lando.dev/basics/installation.html#windows

2. Clone the repo:
   ```
   mkdir ~/sites
   cd ~/sites
   git clone https://github.com/JudicialCouncilOfCalifornia/trialcourt
   ```
3. Start the containers
   ```
   cd ~/sites/trialcourt
   lando start
   ```
4. Create tmp folder
   ```
   mkdir -p ~/sites/trialcourt/data/tmp
   mkdir -p ~/sites/trialcourt/data/private/alameda
   ```
5. Install the libraries
   ```
   lando composer install
   ```
6. Download the database
   ```
   cd ~/sites/trialcourt
   lando dbget "@riverside.live"
   ```
   
   The db dump will be in the data/ folder.  Take note of the [db-filename].

7. Import the db
   ```
   lando dbim data/[db-filename] -d riverside
   ```

8. Clear the cache
   ```
   lando drush "@local.riverside" cr
   ```

9. Generate and visit the login link
   ```
   lando drush "@local.riverside" uli
   ```