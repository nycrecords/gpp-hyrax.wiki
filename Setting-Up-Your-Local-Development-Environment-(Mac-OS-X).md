## Pre-Requisites
1. Homebrew ([https://brew.sh](https://brew.sh))
```bash
# If you don't have Homebrew installed, use the following command to install it.
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# Update Homebrew, if it was already installed
brew update
```
2. Imagemagick:
```bash
brew install imagemagick

# To confirm it JPEG-2000 support is installed
convert -list format | grep "JP2"
```

3. LibreOffice
```bash
brew cask install libreoffice
```

4. FITS
```bash
brew cask install adoptopenjdk
brew install fits
```

5. Redis
```
brew install redis

# Set Redis to launch on boot
brew services start redis
```

6. PostgreSQL
```
brew install postgres

# Set Postgres to start on boot
brew services start postgresql
```

7. Java
```bash
brew install openjdk@8
echo 'export PATH="/usr/local/opt/openjdk@8/bin:$PATH"' >> ~/.zshrc
```

8. rbenv and Ruby
```bash
# Install rbenv and ruby-build
brew install rbenv ruby-build

# Install Ruby 2.5.3
rbenv install 2.5.3
```
## Setting up your application
1. Clone the repository using RubyMine
URL: [https://github.com/nycrecords/gpp-hyrax.git](https://github.com/nycrecords/gpp-hyrax.git)

2. Sets a local app Ruby version
```
rbenv local 2.5.3
```

3. Install bundler
```
gem install bundler -v '2.0.1'
gem install bundler -v "$(grep -A 1 "BUNDLED WITH" Gemfile.lock | tail -n 1)" # Works if we update the bundler version in the Gemfile.lock
```

4. Install gems 
```bash
bundle install
```

5. Setup your development db:
```bash
bundle exec rake db:migrate
```

6. Run solr (separate terminal tab/window)
```
solr_wrapper
```

7. Run fedora (separate terminal tab/window)
```
fcrepo_wrapper
```

8. Create default hyrax resources
```
bin/rails hyrax:default_admin_set:create
bin/rails hyrax:default_collection_types:create
bundle exec rake hyrax:workflow:load
```

9. Create the admin role and a user in the rails console
```
user = User.create(email: 'gzhou@records.nyc.gov')
admin = Role.create(name: "admin")
admin.users << user
admin.save
```