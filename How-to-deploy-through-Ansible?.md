# Requirements

We will assume that you have **Ansible** installed on your machine, if not, please read your package manager's documentation to do so.

- Mac OS X: `brew install ansible`

# Deploying on beta.mangaki.fr

## SSH Keys and access

Assure yourself that one of your SSH keys is inserted on `root@beta.mangaki.fr`, if not, request the sysadmin people with your SSH key for an access.

A way to test is simply to do: `ssh root@beta.mangaki.fr`, if it works, you're ready to go.

## Vault

You also need an access to the Ansible's vault for the beta's secrets.

Request the sysadmin people for the Vault's password. You will most likely need a GPG public key for this, so that we can transmit you the password safely, send it with your request.

Storing the password should be done either in a password manager able to encrypt its contents (e.g. Pass), either in your head.

## Preparing the package

Head into the folder where `setup.py` is stored.

Do a `python setup.py bdist` in your virtualenv, to get a nice Mangaki application packaged in a tar file.  
If you're using Mac OS X, you may use `python setup.py sdist` instead.

Remember the path to the package (most likely `../mangaki/dist/some_stuff.tar.gz`), we will note it down as `$PATH_TO_THE_MANGAKI_TAR_FILE` in the following commands.

## Deployment

Once all of this is set.

Head into the `provisioning` folder in a terminal.

The show starts now.

The basic command is: `ansible-playbook site.yml -e mangaki_source_package_local=$PATH_TO_THE_MANGAKI_TAR_FILE --ask-vault-pass -i inventories/staging/hosts -u root`.

You can add many flags through `-e`, here is the most useful ones:

- `-e mangaki_sync_collectstatic=true`: will collect static with the new package.
- `-e mangaki_sync_migrate=true`: will migrate the database with the new package.
- `-e mangaki_db_load=true -e mangaki_db_dump_path_local=$PATH_TO_THE_MANGAKI_PG_DUMP`: will download the PostgreSQL dump locally located in `$PATH_TO_THE_MANGAKI_PG_DUMP` on the server and `pgrestore` it.

For others type of flags, you can look in the different subfolders of `provisioning`, especially `mangaki_sync`.

Also, you can use different deployment method for the source code, here, we use the package one, but you could also use git or anything else, read the documentation to know more about this.

## In case of error

Ansible may throw up an error to you, in 99 % of the cases, it's a standard error that you can deal with, which would have been thrown to you if you would have done the deployment manually.

Fix it manually, fill a bug report, and resume deployment.

## In case of not seeing changes being reflected on beta

Take a look at the outstanding (current) issues regarding the Ansible deployment and apply the manual fixes (or fix it!).

# Deploying on mangaki.fr

Soon.