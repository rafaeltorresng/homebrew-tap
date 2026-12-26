# Rasc for Homebrew

[Rasc](https://rasc.app) types what you say in any Mac app, writes down your calls and holds unfinished thoughts. Everything runs on your Mac. Free and open source.

```sh
brew tap rafaeltorresng/tap
brew trust rafaeltorresng/tap
brew install --cask rasc
```

Homebrew asks you to trust any tap that is not its own, which is what the second line does.

Needs a Mac with M1 or later and macOS 15 or later. Rasc updates itself afterwards.

To remove it: `brew uninstall --cask rasc`. Your notes stay on your Mac.

Source code: [rafaeltorresng/rasc](https://github.com/rafaeltorresng/rasc)
