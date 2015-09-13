### Build project from the ground
Download repository

    git clone --recursive https://github.com/egel/egelance-pelican-theme.git


Install mandatory software

> Command `npm install` **should work without** `sudo` !!!  If not fix this with
> [this article](http://stackoverflow.com/questions/16151018/npm-throws-error-without-sudo).

1. Installing node:


  ```
  $ sudo apt-add-repository ppa:chris-lea/node.js
  $ sudo apt-get update
  ```

2. Installing `ruby` with gems (via rvm)

  ```
  $ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
  $ \curl -sSL https://get.rvm.io | bash -s stable
  $ gem update --system \
  $ gem install sass compass
  ```

3. Download and bulid project:

  ```
  $ cd ~/<your projects folder>/
  $ git clone git@github.com:egel/egelance-pelican-theme.git
  $ cd egelance-pelican-theme/
  $ sudo npm -g install grunt-cli bower
  $ npm install
  $ bower install
  $ grunt watch
  ```

> You can also link fresh build of theme to your pelican theme folder.
>
> To do so just:
> 1. go thorough development process then build project with command: `grunt`
> 2. Link theme to your site:
>     ln -s <path to egelance repository>/build <path to pelican site>/theme/egelance
> 3. Add `THEME="theme/egelance"` to your **pelicanconf.py** file
> 4. Done! It was that simple :)

Enjoy hacking!
