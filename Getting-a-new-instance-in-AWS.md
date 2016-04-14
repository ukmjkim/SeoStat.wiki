### Installing Rails on free Amazon EC2 Micro
I referred to Mark Dunne installation guide

This is how I setup and ran Rails on Amazon's free EC2 instance.

- I signed up here: [Amazon Elastic Compute Cloud (EC2)](http://aws.amazon.com/free/)
> FYI, requires credit card.

- I created a new instance and chose the default Amazon Machine Image (AMI) which ran Linux x86_64.
The RSA login key was generated and downloaded to my local machine.
I used the default configuration options for free Micro instance.

- I had to wait about a minute for the address for the instance to show up in the EC2 Management window.
Address was ec2-xxx-xxx-xxx-xxx.us-west-2.compute.amazonaws.com

- Connect: ssh -i downloaded_rsa_login_key.pem ec2_user@ec2-xxx-xxx-xxx-xxx.us-west-2.compute.amazonaws.com

- sudo yum update for the 10 to 20 security updates.

- Test: ruby -v outputs ruby 1.8.7 (2012-02-08 patchlevel 358) [x86_64-linux]
- Remove: `sudo yum erase ruby' (This is probably optional)

- Install dependencies: sudo yum install readline-devel git make zlib-devel sqlite-devel.x86_64 gcc g++ svn
- I added gcc,g++, and svn for a more flexible environment.

- Install RVM and latest stable Ruby: curl -L https://get.rvm.io | bash -s stable --ruby
> [RVM Homepage](https://rvm.io/rvm/install), You must go to this site and get the public key

- install ruby devel
> sudo yum -y install make gcc ruby-devel

- install rails
> Install rails: `sudo gem install rails' ..... One hour later...and done.

Versions:
    ```rvm -v => rvm 1.14.11 (stable) by Wayne E. Seguin <wayneeseguin@gmail.com>, Michal Papis <mpapis@gmail.com> [https://rvm.io/]`
    ruby -v => ruby 1.9.3p194 (2012-04-20 revision 35410) [x86_64-linux]`
    gem -v => 1.8.24`
    ```rails -v => Rails 3.2.7`

[ec2-user@ip-10-0-0-195 bin]$ ruby -v
ruby 2.0.0p648 (2015-12-16) [x86_64-linux]
[ec2-user@ip-10-0-0-195 bin]$ gem -v
2.6.3
[ec2-user@ip-10-0-0-195 bin]$ rails -v
Rails 4.2.6
[ec2-user@ip-10-0-0-195 bin]$

Rails Server Error
[ec2-user@ip-10-0-0-195 stat]$ rails s
/home/ec2-user/.rvm/gems/ruby-2.3.0/gems/bundler-1.11.2/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require': There was an error while trying to load the gem 'uglifier'. (Bundler::GemRequireError)

http://www.spidersoft.com.au/2013/how-to-install-node-js-on-aws-ami-linux-instance/

How to install node.js on AWS AMI Linux instance

BY ADMIN · 17 JULY 2013

It’s even simpler than more tutorials are saying. After login to instance, just enable EPEL repository

1

sudo nano /etc/yum.repos.d/epel.repo

change enabled to 1

1
2
3
4
5
6

[epel]
name=Extra Packages for Enterprise Linux 6 - $basearch
#baseurl=http://download.fedoraproject.org/pub/epel/6/$basearch
mirrorlist=https://mirrors.fedoraproject.org/metalink?repo=epel-6&arch=$basearch
failovermethod=priority
enabled=1

update your repo (could take a minute)

1

sudo yum update

and install npm (will also add nodejs)

1

sudo yum install npm

let’s check if it’s working:






1






2

node -v
v0.10.12

Rails server connection refused

[ec2-user@ip-10-0-0-195 stat]$ rails s -b 0.0.0.0
=> Booting WEBrick
=> Rails 4.2.6 application starting in development on http://0.0.0.0:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
[2016-04-09 05:28:43] INFO  WEBrick 1.3.1
[2016-04-09 05:28:43] INFO  ruby 2.3.0 (2015-12-25) [x86_64-linux]
[2016-04-09 05:28:43] INFO  WEBrick::HTTPServer#start: pid=13300 port=3000

Started GET "/" for 108.172.106.60 at 2016-04-09 05:28:56 +0000
Cannot render console from 108.172.106.60! Allowed networks: 127.0.0.1, ::1, 127.0.0.0/127.255.255.255
Processing by Rails::WelcomeController#index as HTML
  Rendered /home/ec2-user/.rvm/gems/ruby-2.3.0/gems/railties-4.2.6/lib/rails/templates/rails/welcome/index.html.erb (1.1ms)
Completed 200 OK in 13ms (Views: 5.9ms | ActiveRecord: 0.0ms)

http://ec2-52-32-204-69.us-west-2.compute.amazonaws.com:3000/

Install Postgresql

[ec2-user@ip-10-0-0-195 stat]$ sudo yum install postgresql-devel
Loaded plugins: priorities, update-motd, upgrade-helper
957 packages excluded due to repository priority protections
Resolving Dependencies
--> Running transaction check
---> Package postgresql92-devel.x86_64 0:9.2.15-1.57.amzn1 will be installed
--> Processing Dependency: postgresql92(x86-64) = 9.2.15-1.57.amzn1 for package: postgresql92-devel-9.2.15-1.57.amzn1.x86_64
--> Processing Dependency: postgresql92-libs(x86-64) = 9.2.15-1.57.amzn1 for package: postgresql92-devel-9.2.15-1.57.amzn1.x86_64
--> Processing Dependency: postgresql92(alternatives) for package: postgresql92-devel-9.2.15-1.57.amzn1.x86_64
--> Processing Dependency: libecpg.so.6()(64bit) for package: postgresql92-devel-9.2.15-1.57.amzn1.x86_64
--> Processing Dependency: libecpg_compat.so.3()(64bit) for package: postgresql92-devel-9.2.15-1.57.amzn1.x86_64

[ec2-user@ip-10-0-0-195 stat]$ gem install pg
Building native extensions.  This could take a while...
Successfully installed pg-0.18.4
Parsing documentation for pg-0.18.4
Installing ri documentation for pg-0.18.4
Done installing documentation for pg after 2 seconds
1 gem installed

[ec2-user@ip-10-0-0-195 stat]$ bundle install
Resolving dependencies...
Using rake 11.1.2
Using i18n 0.7.0
Using json 1.8.3
Using minitest 5.8.4

[ec2-user@ip-10-0-0-195 stat]$ rails s -b 0.0.0.0
=> Booting WEBrick
=> Rails 4.2.6 application starting in development on http://0.0.0.0:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
[2016-04-09 16:52:45] INFO  WEBrick 1.3.1
[2016-04-09 16:52:45] INFO  ruby 2.3.0 (2015-12-25) [x86_64-linux]
[2016-04-09 16:52:45] INFO  WEBrick::HTTPServer#start: pid=14914 port=3000