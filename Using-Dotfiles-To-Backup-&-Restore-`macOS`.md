# Using Dotfiles To Backup & Restore `macOS`

> &nbsp;  
> ️⚠️ **Please Note:**  
> This assumes that you already have a `dotfiles` repository in your personal GitHub account.  
> &nbsp;  
> If you don't have one, go ahead & create a brand-new **Private** repository called `dotfiles` in your personal GitHub account.  
> &nbsp;

## Backing Up Your Old Mac

If you've got `dotfiles` configured on your old _( current )_ Mac environment, now is the time to make sure we've got everything backed up & saved somewhere we'll be able to access later.

Navigate to the directory you've been using to manage your `dotfiles`: _( this could be `~/`, `~/dotfiles` or ... something completely different )_
```sh
$ cd ~/dotfiles
```

If they're not currently being storing these in Git, now's the time... ️🤦🏼‍♂️ What have you been waiting for bruh?!? 🤦🏼‍♂️
```sh
$ git init
$ git remote add origin git@github.com:USERNAME/dotfiles.git
$ git add .
$ git commit -m "Backing up my old Mac's dotfiles 💾"
$ git push origin master
```

Just for the sake of doing so, create a new branch called something like `macOS/old-macbook-backup` & push it up to GitHub:
```sh
$ git checkout -b macOS/old-macbook-backup
$ git push origin macOS/old-macbook-backup
```

## Unboxing Your Brand-New 💪🏻 "Workhorse" 💪🏻

Once you've finally convinced your boss to buy you a brand-new 💰 **"Decked Out"** 💰 Mac ... open up that heavily over-engineered box, peel off all the non-biodegradable _Chinese_ plasticwrap & click the **Power** button in the Touchbar that nobody seems to be able to find!  

Go through all the _tediously boring_ **Initial Configuration** steps _( thanks Apple ... )_. Once you're done with all that crap, it's time to start tinkering with this shit!  

Let's check for & install any/all available **Apple Software Updates**. While we're at it, let's just go ahead & update some of the pre-installed junk that comes pre-installed with `macOS`:
```sh
$ sudo softwareupdate -i -a; sudo gem update --system; sudo gem update; sudo gem cleanup
```

## Setting Up Your New Mac

> &nbsp;  
> 🚨 **IMPORTANT!** 🚨  
> **Do Not Skip This Next Step!** This is 110% absolutely necessary for us to configure & setup  
> all the badass shit I'm about to show you in the rest of this tutorial ...  
> &nbsp;

Install the Command Line Tools ( CLT ) for Xcode:
```sh
$ xcode-select --install,
```

### Install Homebrew
```sh
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

#### Update Homebrew
```sh
$ brew update
```

#### Upgrade Homebrew
```sh
$ brew upgrade
```

#### Verify Your Homebrew Installation
```sh
$ brew doctor
```

### Setup Your New Local DEV Workspace

Create a directory where you can save all your git repositories. I personally like to keep everything organized, so I keep mine in the following directory: `~/Projects/Personal`.
```sh
$ mkdir -p ~/Projects/Personal
```

Clone Your `dotfiles` repository wherever you want:
```sh
$ git clone https://github.com/USERNAME/dotfiles.git ~/Projects/dotfiles
```

Create a symlink to it your `~/Projects/Personal/dotfiles` directory in your user's `$HOME` directory:
```sh
$ ln -s ~/Projects/Personal/dotfiles ~/dotfiles
```

Navigate to your `~/dotfiles` directory:
```sh
$ cd ~/dotfiles
```

The `bootstrap.sh` script will pull in the latest version & copy the files to your `$HOME` folder.
```sh
$ source bootstrap.sh
```

To update, `cd` into your local `~/dotfiles` repository & then:
```sh
$ cd ~/dotfiles && source bootstrap.sh
```

Alternatively, to update while avoiding the confirmation prompt:
```sh
$ cd ~/dotfiles && set -- -f; source bootstrap.sh
```

### Setting Some Sensible macOS Default Settings

When setting up a new Mac, you may want to set some sensible macOS defaults:
```sh
$ ./.macos
```

### Install Homebrew Formulae

When setting up a new Mac, you may want to install some common Homebrew formulae _( after installing Homebrew, of course )_:
```sh
$ ./brew.sh
```

> &nbsp;  
> ⚠️ **Please Note:**  
> Some of the functionality of these `dotfiles` depends on formulae installed by `brew.sh`. If you  
> don’t plan to run `brew.sh`, you should look carefully through the script and manually install any  
> particularly important ones.  
> &nbsp;  
> A good example is `Bash` / `Git` completion: the `dotfiles` use a special version from Homebrew.  
> &nbsp;  

----

## Author

| [![Bruce Bentley](https://secure.gravatar.com/avatar/484adc8a658a351ba4f3b0c92d2353d4?s=200)](http://twitter.com/bruce_bentley "Follow @bruce_bentley on Twitter") |
|:-----------------------------------------------------------------------:|
| [Follow @bruce_bentley on Twitter ⟶](http://twitter.com/bruce_bentley/) |
| [Website ⟶](https://brucebentley.io/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Dev Portfolio ⟶](https://dev.brucebentley.io/) |
