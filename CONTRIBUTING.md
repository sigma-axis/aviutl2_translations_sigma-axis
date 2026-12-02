# Contribution Guide

You can contribute by [adding a new language](#adding-a-new-language) or [adding and improving translations](#editing-translation-files) for existing languages. To work with this repository, follow the steps below:

1.  Fork this repository.
1.  Add or modify the files.
1.  Submit a pull request so I can merge the changes.

After that, I will handle the remaining work required to maintain the repository.

##  How this Repository Works

With each release, all `.aul2` files under each language folder are concatenated into a single file named `<language name>.sigma-axis.aul2`.

Optionally, each language folder can contain a file named `README.md`. It will be included in the release package as `<language name>.README.md` and is intended to contain essential information for users, such as a translated installation guide.

##  Adding a New Language

1.  Duplicate the `Template` folder and name it after the language you are adding (for example, `简体中文`).
1.  [Edit the `.aul2` files](#editing-translation-files) contained in that folder.
1.  Optionally, add `README.md` to that folder.

Each template `.aul2` file is translated into English. Your work will be to translate them into the new language.

It is *NOT* necessary to translate *ALL* files and entries. You may leave some entries untranslated in the hope that someone else will translate them.

##  Editing Translation Files

1.  Translate the lines in `.aul2` files.

    - Under sections of the form `[Japanese Script Name]`, each line is of the form `Japanese Parameter Name=Translated Parameter Name`.
    - Under sections of the form `[Tips.Japanese Script Name]`, each line is of the form `Japanese Parameter Name=Translated Tooltip Text`.
      - The left-hand side may begin with a prefix of the form `Group Name::`, used to distinguish parameters with the same name.
    - Do not modify the line of the form `[Japanese Script Name]` or `[Tips.Japanese Script Name]`.
    - Comment lines start with `#` or `;`.

1.  Add your name to `Translator(s)` at the beginning of each file you edit.

    - You may also include a URL to your account or website.

# Thank You

Thank you in advance for your contribution! I appreciate your work so my scripts will be used by more people worldwide.
