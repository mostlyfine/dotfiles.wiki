コンパイル失敗するときはgrepオプションが悪さをしている。(行番号、color、tmp....)

```shell
$ export GREP_OPTIONS=
```

# plenv

```shell
$ git clone git://github.com/tokuhirom/plenv.git ~/.plenv
$ git clone git://github.com/tokuhirom/Perl-Build.git ~/.plenv/plugins/perl-build
$ git clone git://github.com/Tacahilo/plenv-update.git ~/.plenv/plugins/plenv-update
$ plenv install-cpanm
```

# rbenv

```shell
$ git clone git://github.com/sstephenson/rbenv.git ~/.rbenv
$ git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
$ git clone git://github.com/rkh/rbenv-update.git ~/.rbenv/plugins/rbenv-update
$ git clone git@github.com:sstephenson/rbenv-default-gems.git ~/.rbenv/plugins/rbenv-default-gems
```

# nvm
```shell
$ git clone git://github.com/creationix/nvm.git ~/.nvm
$ source ~/.nvm/nvm.sh
$ nvm install 0.11
$ nvm use 0.11
$ nvm alias default 0.11
```

# ndenv
```shell
$ git clone git@github.com:riywo/ndenv.git ~/.ndenv
$ git clone git@github.com:riywo/node-build.git ~/.ndenv/plugins/node-build
```

# pyenv
```shell
git clone git://github.com/yyuu/pyenv.git ~/.pyenv
pyenv install 3.3.3
pyenv gloval 3.3.3
pyenv rehash
```

## virtualenv
```shell
git clone git://github.com/yyuu/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv
pyenv virtualenv env333
```

## goenv
```shell
git clone https://github.com/syndbg/goenv.git ~/.goenv
```