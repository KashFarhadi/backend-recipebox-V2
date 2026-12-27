[This Project is on the V2-assessment branch here](https://github.com/KashFarhadi/backend-recipebox-V2/tree/V2-assessment)


# backend-recipebox-V2
Here we add editing and favorites recipes to our previous recipebox assessment. For this project we used an external codebase to implement these new features to replicate the experience of working on code you didn't build. Consulting the creator, fundamentally changing the code and refactoring were not allowed.


[Original Codebase by Chris Joy](https://github.com/cmjoy136/recipebox)

[Original Codebase at start of project](https://github.com/KashFarhadi/recipebox)


### Completed by
Kash Farhadi

## Run it

Set `DJANGO_SECRET_KEY` before running Django. The command below generates a
local key for this shell session. A new key invalidates existing signed sessions.
For deployment, supply a separate, persistent random key from your secret
manager. Use the same key across workers and never reuse a key from Git history.
Needs Python 3.13 and [Pipenv](https://pipenv.pypa.io/).

```sh
pipenv sync --dev
export DJANGO_SECRET_KEY="$(pipenv run python -c 'import secrets; print(secrets.token_urlsafe(64))')"
pipenv run python manage.py migrate
pipenv run python manage.py createsuperuser
pipenv run python manage.py runserver
```

Open http://127.0.0.1:8000/ (admin page: http://127.0.0.1:8000/admin/). For local use only: `DEBUG` is on and the secret key is in the repository.

- No database is committed; `migrate` creates an empty `db.sqlite3`.
- Add authors in the admin page (`/admin/`, each author needs a user), because submitting `/authoradd/` raises an error (an old bug, not fixed here).
- The log out link is `/logout`.
