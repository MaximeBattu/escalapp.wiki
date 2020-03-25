**[Home](https://github.com/MaximeBattu/escalapp/wiki)**

**[Developper guide](https://github.com/MaximeBattu/escalapp/wiki/Developper-guide)**

# Prerequisite

- php >= 7.2
- *npm (not an obligation)*

# Getting Started

- clone the application : `git clone https://github.com/MaximeBattu/escalapp.git` 
- open command terminal in the folder created/cloned
- install composer : `composer install` OR `php composer.phar install`
- install composer dependency : doctrine (to make sure update migration are working ) : `composer require doctrine/dbal`
- create or replace sqlite file : `database.sqlite` in `database/`
- *duplicate file `.env.example` and rename it `.env` => situated at the root of the folder `escalapp`*
- *open the following file `.env` and modify `DB_DATABASE` you have to pass the absolute path to `database.sqlite`*