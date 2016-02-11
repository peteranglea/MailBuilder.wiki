# Requirements
* PHP 5.2 or above
* MySQL (preferably 5.6 or above)
* [Ruby](https://www.ruby-lang.org/) and [Sass](http://sass-lang.com) (optional)
* [Node.js](http://nodejs.org) (`npm`)

If you have not already done so, you will want to install the `grunt-cli` package globally. You'll be using grunt to precompile and concatenate all template components and associated scripts you add to MailBuilder.
```
$ npm install -g grunt-cli
```

# Installation/Setup
## 1. Get Dependencies
Begin by cloning the MailBuilder repo and running...
```
$ npm install
```
... in the project folder

## 2. Set up database
Next, you'll need to setup the MySQL database, tables, and user

Create a new database (or use an existing one ) and create two tables inside there: `emails` and `folders`.
```sql
CREATE TABLE IF NOT EXISTS `emails` (
  `id` int(11) NOT NULL,
  `folder` int(11) NOT NULL,
  `email_name` varchar(200) NOT NULL,
  `template` varchar(100) NOT NULL,
  `content` mediumtext,
  `date_added` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `date_updated` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `hash` varchar(100) DEFAULT NULL
);
ALTER TABLE `emails`
  ADD PRIMARY KEY (`id`);
ALTER TABLE `emails`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT,AUTO_INCREMENT=3;
```
```sql
CREATE TABLE IF NOT EXISTS `folders` (
  `id` int(11) NOT NULL,
  `name` varchar(200) NOT NULL
);
ALTER TABLE `folders`
  ADD PRIMARY KEY (`id`);
ALTER TABLE `folders`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT,AUTO_INCREMENT=3;
```
**Note:** If you are using MySQL < 5.6, it will throw an error on the multiple datetime fields. MailBuilder will also work with the following query for lesser versions of MySQL, you just won't have the benefit of using the date_added field.
```sql
--
-- FOR VERSIONS OF MYSQL < 5.6 ONLY!
--
CREATE TABLE IF NOT EXISTS `emails` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `folder` int(11) NOT NULL,
  `email_name` varchar(200) COLLATE utf8_bin NOT NULL,
  `template` varchar(100) COLLATE utf8_bin NOT NULL,
  `content` mediumtext COLLATE utf8_bin,
  `date_added` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00',
  `date_updated` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `hash` varchar(100) COLLATE utf8_bin DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 COLLATE=utf8_bin AUTO_INCREMENT=5 ;
```
Create a few records in the `folders` table (for now, until a GUI is made for that) so that you have a destination for new emails that you create.
```sql
INSERT INTO `folders` (`id`, `name`) VALUES
(1, 'Newsletters'),
(2, 'Transactional');
```
Optionally, you might also want to create a unique user for your MailBuilder tables (make sure it has write access). 

## 3. Make your config.php file
Make a copy of the `config.sample.php` file and save it as `config.php`. Change the variables at the top to match your database configuration and other environment variables. When you fetch updates from this repo in future, check the new `config.sample.php` for any additions/changes you might need to make to your config file.

## 4. Get some templates!
Go download some MailBuilder templates to use. [Here's a good boilerplate template to get you started](https://github.com/peteranglea/mailbuilder-cerberus-fluid). Learn more about [creating and downloading templates here](https://github.com/peteranglea/MailBuilder/wiki/Templates).

**Whew! You made it.** Now you're ready to roll!