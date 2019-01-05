# VM install

As of January 2019, our VM is working! But not on Windows, because of Ansible.

Requires [Vagrant](https://www.vagrantup.com/downloads.html), which in turn requires something like VirtualBox.

Move to the mangaki folder, then:

    vagrant up
    vagrant provision  # May be required
    vagrant ssh  # Will open a tmux
    # You can detach the tmux by pressing Ctrl + b then d

And voilà! You can access Mangaki at http://192.168.33.10:8000 (or http://app.mangaki.dev if you have `vagrant-hostupdater`).