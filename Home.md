# Git and GitHub Workflow 😃  
## After downloading Git
1. Set up your user name using `git config --global user.name "<your name>"`
2. Configure your e-mail with `git config --global user.email "<your email>"`
## Two must-have steps 
1. Fork to your repository ( repo ) a project that you want to work on ( If you like their project, you can give it a ⭐️ ). If you're working on your own repo, ignore this step.
2. Clone the forked repo down to your local computer over SSH or HTTPS. If you like to use SSH, you should first set up SSH keys on your local host, then configure your GitHub account to use the SSH key ( for more information about configuration, go to [this link](https://help.github.com/en/articles/adding-a-new-ssh-key-to-your-github-account) ). To generate SSH key, type ( Currently, I've just tried on Windows! ) :
> ssh-keygen  -t  rsa

## Do something -> Add -> Commit -> Do something -> ...
1. If you want to associate your Git Bash with your Sublime Text or Notepad++, refer to [this link](https://help.github.com/en/articles/associating-text-editors-with-git).
2. The very basic two git commands are `git log` and `git status`. The former shows you the history of commits in the working branch while the latter let you know if your branch is up-to-date with origin/master, the one that you forked from; changes that you made and what you have added.
3. The command `git add` is to make all of your changes ready for committing. You can specify the file changed by including its name behind.
4. Committed changes will be recorded permanently in your local project by Git and they are the track of your working. To commit, use `git commit -m "<Message about the changes>"`. Please write meaningful and helpful messages to tell your future self ( and your co-worker ) what was the commit about.

## Collaboration (Coming soon!)