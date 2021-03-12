Setting up a local of the IDS-UI is relatively easy to do. 
The following wiki explains how to set up the required ruby environment for development.

Clone/Pull the latest version on repositaory. 

Windows:
- Download [ruby installer](https://rubyinstaller.org/)
- Use recommended settings from .exe file
- Once downloaded, search and open "RubyGems documentation server"
- Search and open "Command prompt with ruby"
- CMD `gem install jekyll bundler` #installs necessary packages
- CMD `gem install bundler`        #installs necessary packages
- CMD `cd ids-ui-file-path`        #change directory to where your file is stored
- CMD `bundle exec jekyll serve`   #serves website content on localhost

