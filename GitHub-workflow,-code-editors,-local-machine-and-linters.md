### Github workflow
For every feature, fix or added document i'll create a new branch. This will be helpful in keeping my code error free and easily manage-able for when i'm working on different features and releases.
These branches will be named as follows: the first part of the branch name will contain the type of branch. Is this branch a new feature? a fix? a new document? etc. The second part of the branch will contain the name of the feature/fix/document. This will keep everything nice and tidy. 

Exaple: feature/login

Commits messages will be kept short and contain a head which describes the gist of the commit, and a longer description could be added when necessary. 

Furthermore, i will have a dev branch and a master branch. The master branch will be deployed to heroku, the dev branch will be used as the final step before going live.


### Code editor

![vscode](https://user-images.githubusercontent.com/43436118/59795696-14be7f80-92dc-11e9-8555-84ba0d91a1f3.PNG)
VsCode using dracula theme.

After seeing my lecturer uses VScode i decided to give it a shot. Having not used anything but Sublime Text up until this point the feature-rich VScode was a welcome change. The reasons i prefer VSCode over Sublime:

Git support. Being able to see incoming changes, resolve merge conflicts and having an easy-to-see overview of what files are up-to-date all in your editor helped me (a git noob) learn faster and be more productive.

Countless extensions and plug-ins. Wheter you want linters, color pickers or literal explosions when you type, VSCode's appstore-like extension browser seems to have you covered. Again, just like with git, having all of this functionality right there in the editor is a huge plus.

Comparing this to the package control of Sublime, VSCode seems to have a much easier to use UI and a more foregiving learning curve when it comes to git for a newcomer while still retaining a large span of features and expandability.

Another huge plus to VSCode is the fact that Sublime doesn't have an inbuilt terminal, which is a very nice feature.

### Local machine

![terminal](https://user-images.githubusercontent.com/43436118/59796921-cf4f8180-92de-11e9-8859-397a2dd8e47e.PNG)
My local machine

During this project, we were also asked to customize our local machine. Seeing as i use windows, i decided to use the standard Command Prompt, since i've used this (and the bash shell) before and it worked easily and to my liking. I decided to keep my terminal simple, with just the simple tweak of changing my text to green, mainly to look cooler. I also added some aliases to my bashrc file to make my life a little easier.

![aliases](https://user-images.githubusercontent.com/43436118/59797559-3e79a580-92e0-11e9-9d08-a935719c7419.PNG)
Added aliases for comming things like git pull and git status.


### Linters
What are linters? Lint, or a linter, is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs. During this project linters will mainly be used to keep the code conventions/style consistent across my team. Linters generally allow you to set-up custom rules, wheter you want to use single or double quotes, spaces or tabs, linters help you keep your code consistent.

After doing some research for this project and comparing different linters, my choice came down to these few.

JSLINT
Pros
+ Pre configured

Cons
- Not user configurable
- No custom rules
- Limited documentation

ESLINT
Proe
+ Completely configurable
+ Custom rules
+ ES6
+ Good documentation'

Cons
- Needs a bit of tinkering due to the extreme amount of configuration

JSHINT
Pros
+ Good community support
+ User configurable(enable/disable rules)
+ ES6 Support

Cons
- No custom rules

Seeing all of these pro's and cons together, i came to the conclusion that ESLint seems to be the best fit. A good amount of community support and the abillity to configure all of your rules seems to be the most flexible solution, even if it takes some tinkering to get it set up.