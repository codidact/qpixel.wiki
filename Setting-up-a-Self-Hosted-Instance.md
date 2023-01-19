> **IMPORTANT: This page is a work in progress.**

To a certain degree the installation instructions in [INSTALLATION.md](/codidact/qpixel/blob/develop/INSTALLATION.md) also apply here. However, when running a server in production a lot of other concerns and small details come up. This guide attempts to clarify and give more instruction for setting up a full production instance of QPixel as a self-hosted service.

## Configuration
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

## 
After you have made a choice for how you want to configure QPixel, we can move on to installing everything.

## Installation
### Installing system libraries
Follow the instructions in the [installation guide](/codidact/qpixel/blob/develop/INSTALLATION.md) until `Install QPixel` to install Ruby and the necessary system libraries.

### Installing dependencies
As most open source systems, QPixel has a lot of dependencies. QPixel users bundler, which is a package manager for ruby.
