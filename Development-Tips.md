### Management Commands
* run **`manage.py run`** to start the django development server
* Before opening a pull request, running these could be helpful (otherwise, our CI will fail)
   * run **`manage.py test`** to run the test suite
   * run **`manage.py lint`** to run the linter
   * run **`manage.py format`** to run the code formatter
* run **`manage.py migrate`** whenever you pull changes with new migrations
* run **`manage.py makemigrations`** whenever you change any models
* run **`manage.py reload_testdata`** to throw away the database and reload the test_data
* run **`manage.py scss --watch`** if you want to compile your stylesheets automatically. (otherwise this happens only once on `manage.py run`)
* run **`manage.py shell_plus`** to interactively test python code
   * in contrast to `shell`, this automatically imports e.g. all models.
* use **`manage.py dump_testdata`** for creating a new test_data.json
* run **`manage.py translate`** as a shortcut for `makemessages` for the required German translation with appropriate arguments

### Git
We have a list of commits that clutter `git blame` history in `.git-blame-ignore-revs`. You can pass `--ignore-revs-file .git-blame-ignore-revs` to git in order to ignore these commits. You probably want to set up your git to automatically do this, using:
```bash
git config blame.ignoreRevsFile .git-blame-ignore-revs
```

### Linting and Code formatting
It probably makes sense to integrate our linter, `pylint`, and our code formatter, `black`, into your IDE. You can also [set up precommit hooks](https://ljvmiranda921.github.io/notebook/2018/06/21/precommits-using-black-and-flake8/) to automatically run these when committing.

### Translation
Use [poedit](http://poedit.net/) to edit the translation files

### Automatic Environment Activation

To automatically activate the `nix develop` environment when entering the `EvaP` directory, you can install [`direnv`](https://direnv.net/) and [`nix-direnv`](https://github.com/nix-community/nix-direnv).
Afterwards, create the file `.envrc` with the following contents:
```
use flake
```

### Extra Packages

To install additional packages in the `nix develop` environment, use the `extraPackages` and `extraPythonPackages` arguments when importing `shell.nix` in `flake.nix`. 
Find the packages you are looking for at https://search.nixos.org/packages.
Make sure to not include these changes in your git commits.
You can use `git update-index --assume-unchanged`, if you know what you are doing.

### Testing EvaP running behind a full webserver (apache) instead of the django development server
There's an apache server installed in the vagrant vm. It is running by default and accessible on the host machinne at http://localhost:8001:
* you have to run **`service apache2 reload`** when python code changes
* you have to run **`manage.py collectstatic`** when static files change
* easiest way to reroute console output to apache error logs: put **`sys.stdout = sys.stderr`** into manage.py
* access logs via: **`sudo su -c "less /var/log/apache2/evap_error.log"`**