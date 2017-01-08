### Build project from the ground

Install mandatory software

> Command `npm install` **should work without** `sudo` !!!  If not fix this with
> [this article](http://stackoverflow.com/questions/16151018/npm-throws-error-without-sudo).

1. Installing node:

  ```shell
  # Install via nvm
  wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.0/install.sh | bash
  nvm install 6 # at least node v5
  nvm alias default 6
  nvm use 6
  ```

2. Install Ruby

  ```shell
  wget https://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.0.tar.gz
  tar xvfz ruby-2.4.0.tar.gz
  cd ruby-2.4.0
  ./configure
  make
  make install
  
  # after installation
  gem update --system
  gem install sass compass
  ```

3. Download and build project:

  ```shell
  cd ~/<your projects folder>/
  git clone --recursive https://github.com/egel/egelance-pelican-theme.git
  cd egelance-pelican-theme/
  ln -s $(pwd)/egelance-pelican-theme/gulp_src/gulpfile.js ./
  ln -s $(pwd)/egelance-pelican-theme/gulp_src/build.config.js ./
  npm -g install gulp
  yarn install
  gulp watch
  ```

> You can also link fresh build of theme to your pelican theme folder.
>
> To do so just:
> 1. go thorough development process then build project with command: `grunt`
> 2. Link theme to your site:
>     
>     ln -s <path to egelance repository>/build <path to pelican site>/theme/egelance
>     
> 3. Add `THEME="theme/egelance"` to your **pelicanconf.py** file
> 4. Done! It was that simple :)

Enjoy hacking!
