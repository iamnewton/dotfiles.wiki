Here's a list of things to test in order to ensure the installation was successful.

1. Verify there were not errors in the log or stdout
    1. `stdout` verification should be straightforward as you're just looking at the output printed to the Terminal window.
    2. To verify there are no errors in the log
        1. Open up the Console.app (`open /Applications/Utilities/Console.app`) and look under Files > ~/Library/Logs > dotfiles.log and look for anything that printed out `ERROR:` after the timestamp
        2. Run `cat ~/Library/Logs/dotfiles.log | grep "ERROR"` and check in `stdout`.
    3. **N.B.** - any warnings are okay, but you should still read them to ensure it doesn't conflict with your setup.
2. Open a new tab in Terminal to ensure there are no errors printing out in the `$PS1` or command prompt.
    1. While you're there be sure to verify that the colors are correct in any directory as well as the syntax and symbols.  Check the [README](https://github.com/chrisopedia/dotfiles/blob/master/README.md#custom-bash-prompt) to ensure the symbols match.
    2. Be sure to check within a directory that is versioned by Git, so `cd $(dotfiles --prefix)` will put you into this repository to verify.
3. Check all flags work (`--prefix`, `-v, --version`)
4. Check man page works by running `man dotfiles`.
5. Check each command installed works
    1. [Homebrew formulae](https://github.com/chrisopedia/dotfiles/blob/master/README.md#homebrew-formulae)
    2. [Ruby gems](https://github.com/chrisopedia/dotfiles/blob/master/README.md#ruby-gems)
    3. [Node packages](https://github.com/chrisopedia/dotfiles/blob/master/README.md#node-packages)
    4. [ViM plugins](https://github.com/chrisopedia/dotfiles/blob/master/README.md#vim-plugins)
6. Ensure no errors with ViM by just opening it up.  If there are errors, then they will surely show on launch.
7. Run `vim --version` to ensure `+python3` is enabled.
7. Ensure &lt;tab&gt; completion works on `dotfiles` command, as well as all other libraries installed.
8. Check if all symlinks were set up.  
    1. Change to your home directory.
    2. Ensure that all symlinks are pointing to the `/usr/local/opt/dotfiles/` directory.
    3. Easiest way to verify is to check against [/usr/local/opt/dotfiles/opt/symlinks](https://github.com/chrisopedia/dotfiles/blob/master/opt/symlinks) file 
    4. One exception is the `.gitconfig`, which should just be in your `$HOME` directory as it gets copied over.
10. Ensure the correct `$SHELL` is set to Homebrew version (`/usr/local/bin/bash`)
11. Verify Git user and email are set up in the configuration
    1. Run `git config --global --get user.name`
    2. Run `git config --global --get user.email`
    3. Run `which git` to verify its pointing at `/usr/local/bin/git`
12. Verify `.inputrc` works by typing in a really long command and then pressing `esc` and moving around the commands like you would in ViM.
13. Run commands:
    1. `echo $SHELL` to ensure bash is pointed to the correct shell; should expect `/usr/local/bin/bash`
    2. `echo $BASH_VERSION` to ensure bash has been upgraded; should expect **~4.3.18** or greater
14. `which php` to ensure `/usr/local/bin/php`