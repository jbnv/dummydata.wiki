I needed an easy, convenient way to generate dummy data for Web forms on the fly. I had never written a Chrome extension before. So I made this application. 

Directories:

* `core`: Files for the core functionality.
* `background`: Code and files specific to the background page for the extension.
* `options`: Code and files specific to the options page.
* `languages`: Files for language-specific functionality.
* `countries`: Files for country-specific functionality.
* `lib`: Libraries from other sources.

Word lists come from my [WordLists](https://github.com/jbnv/WordLists) project. The extension downloads data from WordLists each time it runs.