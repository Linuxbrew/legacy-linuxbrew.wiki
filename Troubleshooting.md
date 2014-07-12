Troubleshooting Linuxbrew
=========================

If you can reproduce your issue by compiling the software package outside of Homebrew/Linuxbrew, please report your issue to that project's maintainers.

Linuxbrew is a fork of Homebrew. If you believe your issue is specific to Linux, please [report your issue to Linuxbrew][linuxbrew-issues]. If you believe your issue is specific to Homebrew but not specific to Linux, please [report your issue to Homebrew][homebrew-issues].

Please [install the dependencies of Linuxbrew][deps] using your distribution's native package manager.

[linuxbrew-issues]: https://github.com/homebrew/linuxbrew/issues
[homebrew-issues]: https://github.com/homebrew/homebrew/issues
[deps]: https://github.com/Homebrew/linuxbrew#dependencies

Troubleshooting Homebrew
=========================

<big><big>
PLEASE,<br>
PLEASE,<br>
PLEASE run `brew update` and `brew doctor` *BEFORE CREATING AN ISSUE*!</big></big>

<big><big>If you create an issue, please copy the output of running

 * `brew --config`
 * `brew doctor`
 * `brew install -v <formula name> 2>&1`

and paste it into a [Gist](https://gist.github.com), and provide a link to this gist in your issue.</big></big>

<big><big>Thank you!</big></big>

## 1) Check for Common Issues
* Run `brew update` — then try again.
* Run `brew doctor` — the doctor diagnoses common issues.
* Try using the old environment, e.g. run `brew install --env=std graphviz`.
* If you’re installing something Java-related, maybe you need the [Java Developer Update][Apple Connect]?
* Check that *Command Line Tools for Xcode* (CLT) and/or *Xcode* are up to date.
* If things fail with permissions errors you should check the permissions in `/usr/local`. If you’re unsure what to do, you can:
```bash
sudo chown -R $(whoami) /usr/local
```
But really you should know what you’re doing.
* Read through the [[Common Issues]] page


 \* <sub> `brew --config` will list these versions. If you have Xcode installed, check the App Store for upgrades and in Preferences for CLT upgrades. If you only have the CLT installed, then check [Apple Connect][].</sub>

### Listen to Dr. Brew

* __Update your Xcode and Command Line Tools for Xcode!__ Make sure that Xcode is up-to-date in the App Store. Check the CLT package is up-to-date (either via Xcode, Preferences or at [Apple Connect][]).
* If `brew doctor` warns about unbrewed dylibs, **these seriously cause build trouble**. Yes, we know it’s hard to know what to do with this warning. But it’s hard to advise!
* If `brew doctor` tells you to reinstall Xcode. If you have Xcode 4.3 or later, and `clang --version` returns an outdated version, but `xcrun clang --version` returns a newer. Then you'll need to reinstall Command Line Tools. Uninstall using **[remove_CLI_tools.sh](http://www.cocoanetics.com/2012/07/you-dont-need-the-xcode-command-line-tools/)** script, reopen Xcode and you should be able to install Command Line Tools again. Finally, `clang --version` should show the correct version.

## 2) File a Ticket for the Bug

We’ll fix the bug if you ticket it. In the following instructions replace *\<formula name>* with the name of the formula that failed to build.

1. [Create a new ticket](https://github.com/Homebrew/homebrew/issues/new). If the formula comes from another tap, like [josegonzalez/php](https://github.com/josegonzalez/homebrew-php/) or [homebrew/dupes](https://github.com/Homebrew/homebrew-dupes/), please create a ticket there;
2. Title it “\<formula name> failed to build on 10.x”, where 10.x is your version of OS X;
3. Upload relevant debugging information by either:
  * Manually creating a new [Gist](https://gist.github.com), that contains the following:
     1. The output from `HOMEBREW_MAKE_JOBS=1 brew install -v <formula name> 2>&1`,
     2. The contents of the largest numbered log in `~/Library/Logs/Homebrew/<formula name>`, e.g. `03.make`,
     3. The output from `brew doctor`, and
     4. The output from `brew --config`.
  * Alternatively, use `brew gist-logs --config --doctor <formula name>`.
4. Link to the gist in your ticket. Be sure to post the `https:` link from the browser bar and not the `git:` link.

Thank you!

[Apple Connect]:http://connect.apple.com
