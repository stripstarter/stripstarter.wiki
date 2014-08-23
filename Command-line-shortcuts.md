## Shortcuts

In this repo is the `shortcuts.sh` file.  If you execute it, it'll add to your .bash_profile the following:

```bash
# Rails aliases
alias be="bundle exec"
alias bet="RAILS_ENV=test bundle exec"
alias scommit="git commit --author='Stripstarter <stripstarter@gmail.com>' -m"
```

This will let you do `bet rake db:migrate` to migrate your test database, for example.

*Most importantly* it allows you write commits as the Stripstarter user.  Assuming your public ssh key is already on the Github Stripstarter user account, simply do:

`scommit "Some message"` instead of `git commit -m "Some message"` and your commit will appear as originating from the Stripstarter user.