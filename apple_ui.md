# UI

_BEWARE: old stuff, I don't have many Macs around anymore._

## Clickable scripts

Name them "//something//.command". They will be executed in a Terminal.

## Dock

Set the dock in the lower left corner with:

    defaults write com.apple.dock pinning end

and set unscaled icons [option+drag the divider].

## Keyboard

### Keybindings

See:

*  [http://www.danrodney.com/mac/](http://www.danrodney.com/mac/)
*  [http://support.apple.com/kb/ht1343](http://support.apple.com/kb/ht1343)

### Misc Keys

#### Screenshot

*  command-shift-3: Full Screenshot
*  command-shift-4: Region Screenshot
*  command-shift-4 + space + click: Window Screenshot

#### Eject

*  ctrl-shift-eject: Turn off (blank) display
*  option-command-eject: Sleep
*  ctrl-command-eject: Restart
*  ctrl-option-command-eject: Shutdown

#### Dead keys (accents) - Italian keyboard

*  option-8: áéí...
*  option-9: àèì...
*  option-ì: âêî...
*  option-u: äëï...
*  option-n: ãõñ...

##  Global environment variables 

To define an environment variable for an user (loaded at login, and not only in a shell) add it in `~/.MacOSX/environment.plist`

See [http://developer.apple.com/qa/qa2001/qa1067.html](http://developer.apple.com/qa/qa2001/qa1067.html) for details.

## Locales

If you want to use Os X in English but keeping a national (i.e. European) format for dates,
time and value you cannot do a sensible configuration via System Preference (unless selecting **Custom** as a Region and fiddling way too much with the settings).

An easy solution is to set your locale via terminal. If, for example, you want to use English but using Italian formats you can issue:

    $ defaults write -g AppleLocale 'en_IT'

##  External documentation and samples

*  [Awesome OS X Command Line](https://github.com/herrbischoff/awesome-osx-command-line)
