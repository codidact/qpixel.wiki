> **IMPORTANT: This page is a work in progress.**

To a certain degree the installation instructions in [INSTALLATION.md](/codidact/qpixel/blob/develop/INSTALLATION.md) also apply here. However, when running a server in production a lot of other concerns and small details come up. This guide attempts to clarify and give more instruction for setting up a full production instance of QPixel as a self-hosted service.

## Important information about configuration
In ruby, the difference between a config file and a code file is quite blurry. Most "config" files in the `config` directory are just ruby files with some relatively simple code in them setting a bunch of fields. This makes ruby flexible (you can put code in your configs to make them adapt to the context!), but also a bit more challenging to understand if you are used to just `yml` files with keys in it. This added complexity also means that the config files are bound to change a bit more than you are used to. For bigger upgrades to QPixel you should expect to have to adapt your config files to match. If we add major dependencies, there is likely to be a so-called initialization config file which needs to be added.

Since you will be configuring your server differently than it comes "out of the box" from QPixels github repo, you need to make a decision on how you want to achieve this. The key problem is that you generally want to stay up to date with QPixel updates and changes, but that you do want potentially vastly different versions of some of the "config" files (which are actually code files). When the QPixel config files get updated, you may want to (or have to) also update your "config" files with those changes. Below we give a few different options for achieving this.

### Option 1: Clone and forget (Recommended)
Clone it once, configure everything on the server directly and forget about it. You could even keep git in there to pull occasionally to pull in new changes (only recommended if you are familiar with git).

The main advantage is that it is the most straightforward to set up and configure.

### Option 2: Create a deployment script
It is possible to create a deployment script to deal with turning a folder containing a clone of the repository into a production ready version for your server. This would involve replacing certain files with files from other locations (e.g. replace some configs with symlinks to their properly configured versions).

NOTE: There is a library called Capistrano which attempts to make this process simpler. With a Capistrano definition, it takes care of writing a script and linking the right files while allowing new files to remain unchanged. On a continuous integration server you could have it automatically deploy to your server. A capistrano definition for QPixel could look like this: [base deploy configuration](https://gitlab.ewi.tudelft.nl/eip/answers/qpixel/-/blob/eip-develop/config/deploy.rb), [server specific additional configuration](https://gitlab.ewi.tudelft.nl/eip/answers/qpixel/-/blob/eip-develop/config/deploy/production.rb). You need quite a bit of capistrano knowledge if you want to go this route, as it requires you to set up the files in the correct way. More information can be found on [https://capistranorb.com/](https://capistranorb.com/).

### Option 3: Fork the repository
As an extension of option 1, you could of course also fork the repository and store your changes there. Do take care that you keep your configuration secret or that you sufficiently protect your system where you host your git repository. Perhaps you leave some changes out and combine this option with a deployment script for the last bits. The main advantage is that you can more easily deploy your setup with configs to multiple servers.

### Finalizing
After you have made a choice for how you want to configure QPixel, we can move on to installing everything.

## Installation
You have two options for installing QPixel. The first option is to use the existing docker image and adapt it a bit to your needs. This means you don't have to deal with most of the setup hassle. However, the docker image in this repository was intended to set up a quick development instance, so some modifications may need to be necessary to get a performant production setup. See the [installation guide](/codidact/qpixel/blob/develop/INSTALLATION.md) for more information on using docker.

The other option is to install ruby and required libraries directly to your server. This also means you will need to run Redis and MySQL on your server (or connect to instances of these running elsewhere).

### Installing system libraries
Follow the instructions in the [installation guide](/codidact/qpixel/blob/develop/INSTALLATION.md) until `Install QPixel` to install Ruby and the necessary system libraries.

### Installing dependencies - Bundler
As most open source systems, QPixel has a lot of dependencies. QPixel users bundler, which is a package manager for ruby. Install it with:

```
gem install bundler
```

There are a few things you should know about bundler that will be important to you.

#### Installed to the user
By default, Bundler installs its packages to a location specific to the user. This means that you should make sure that the user which will be executing your system, is the one under which you install the packages. Otherwise, you may want to set a custom location to install your dependencies to, and point the executing user to this location.

#### Packages added to the path
Some dependencies come with executable commands that you can run from the command line. For example, the rails framework adds some essential commands to manage your webserver. By default these packages are added to your path such that you can execute the commands. If this is not the case (for whatever reason), you can prepend any command with `bundler exec` to execute it in the correct context.

#### Commands use the latest version, not the current version
When you run a command from the command line (without prepending bundler exec), bundler will use the LATEST VERSION of the package installed to execute the command. Even when QPixel defines an older version of the package to be used, it will pick the latest version installed. This can be relevant when you have multiple ruby systems installed on one server, or when you are attempting to rollback after a failed update. To prevent inter-version problems, prepend all commands with `bundler exec` to ensure that the correct version of the library is used.

#### Finalizing
Having read all this, go ahead and install the dependencies with:

```
bundler install
```

## Configuration


## Optimizing performance and preventing issues
### MySQL
#### UTF8-MB4
Make sure that you use utf8mb4 as encoding for your database, such that support for multi-byte characters (e.g. emoji) works. All tables will be created by rails using the correct encoding already.

#### MariaDB
You can also use MariaDB, but you will need to replace all occurrences of `utf8mb4_0900_ai_ci` with `utf8mb4_unicode_ci` in `db/schema.rb`. This is because MariaDB does not support utf8 v9. In practice you will not notice any major differences from these collation differences, only where the database is used for sorting and special characters are important for the order.

#### Timezone definitions
QPixel needs timezone definitions to be loaded into MySQL to function properly.

> TODO: Add instructions on how to import these.

### Redis
Redis is used as semi-permanent cache storage by QPixel. It is essential that redis is fast(er than your database), so it is recommended to run redis on the same server as QPixel.

We recommend to configure redis to have a maximum amount of memory it can use (to an appropriate amount for your server), and to use the least frequently used strategy (allkeys-lfu) to evict keys when redis is full. The configuration on Ubuntu can be found under `/etc/redis/redis.conf`. You should set the following keys:

```
maxmemory <appropriate maximum>
maxmemory-policy allkeys-lfu
```