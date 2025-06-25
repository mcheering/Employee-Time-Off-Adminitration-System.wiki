#Windows:
## Using WSL:
### Open a Windows PowerShell and utilize the command:
#### _wsl --install -d Ubuntu-24.04_ (This will install a Ubuntu Server)
### In the PowerShell terminal run the command:
#### _wsl.exe -d Ubuntu-24.04_ (This will start the Ubuntu Server)
### Once the Ubuntu Server spins up it will open a Linux terminal. Run the following commands:
##### curl https://mise.run | sh
##### echo 'eval "$(~/.local/bin/mise activate)"' >> ~/.bashrc
##### source ~/.bashrc
##### sudo apt update
##### sudo apt install -y \
  build-essential libssl-dev libreadline-dev zlib1g-dev libyaml-dev \
  postgresql postgresql-contrib libpq-dev \
  nodejs npm
##### sudo service postgresql start
##### sudo -u postgres createuser $USER -s
##### mise use --global ruby@3.4.3
##### gem update --system
##### gem install bundler rails
##### git clone https://github.com/mcheering/Employee-Time-Off-Adminitration-System.git
##### cd Employee-Time-Off-Adminitration-System
##### bundle install
##### rake db:create
##### rails db:migrate
##### rails db:seeds
##### rails s