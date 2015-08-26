The directories `csl` and `csl-locales` are submodules, meaning they are pegged to a commit in https://github.com/citation-style-language/styles. This is where we pull our citation style slugs from. To update our citation styles, therefore, we simply need to update our `csl` and `csl-locales` directories by doing a `git pull` for each of them. The full instructions, including how to test the latest changes locally, are as follows:

* Clone the Talis citeproc repo to your host machine
```bash
    git clone https://github.com/talis/citeproc-node.git
```

* We want to get this citeproc repo running on our RL VM so we can test it before pushing to master
```bash
    # Make sure your RL repo is up to date
    cd /vagrant/talis/rl-app && git pull
    # Halt your vagrant machine
    cd scripts/vagrant && vagrant halt
    # Open your Vagrantfile
    vi Vagrantfile
    # Add the following line and save: 
        config.vm.synced_folder "/path/to/repo/citeproc-node", "/vagrant/talis/citeproc-node"
    # Bring your VM back up and ssh into it
    vagrant up & vagrant ssh
```

Note: To get rid of the citeproc repo from your VM when you're done, you will need to delete this line from your Vagrantfile, and delete the `/vagrant/talis/citeproc-node` directory inside your VM.

* Stop the default version of citeproc so we can instead use our new citeproc repo
```bash
    # Make sure puppet is not running
    sudo service puppet stop
    # In order to stop the citeproc-js service starting the citeServer, we can rename the file temporarily (we'll want to return the script to its home once we're done - running puppet should fix it)
    sudo mv /usr/local/citeproc-node/lib/citeServer.js /usr/local/citeproc-node/lib/citeServer.js.back
    # Now find the process id of citeServer and kill it
    ps -ef | grep cite
    > root    845    1  0 10:03 ?    00:00:00 /opt/node-v0.8.6-linux-x86_64/bin/node /usr/local/citeproc-node/lib/citeServer.js
    # So the process id is 845
    sudo kill 845
```

* Clone the submodules `csl` and `csl-locales` and update each submodule by pulling from master
```bash
    cd /vagrant/talis/citeproc-node && git submodule update --recursive --init
    # Update `csl`
    cd /vagrant/talis/citeproc-node/csl
    git checkout master
    git pull
    # Update `csl-locales`
    cd /vagrant/talis/citeproc-node/csl-locales
    git checkout master
    git pull
```

* Run our new version of citeproc
```bash
    cd /vagrant/talis/citeproc-node$ && node lib/citeServer.js
    # Point your browser to http://life.ac.uk, go to a list, and click on 'View citations'
    # Test your changes 
```

* If you are happy with your changes, raise a PR for them in the Talis (not Zotero) citeproc repository - make sure you choose 'talis/citeproc-node` as the base repo!
```bash
    git checkout -b update-citeproc
    git status
    # Check that you are only committing updates to `csl` and `csl-locales`
    git add --all
    git commit -m "Update to latest citation styles"
    # Raise your PR, get it reviewed then merge.
```

* Merging a PR will kick off a Bamboo build [here](https://aspire.jira.com/builds/browse/CIT-CIT). Once you get a successful build, you can update puppet with the new citeproc version hash. This can be found in the last line of the build log in Bamboo appended to the distribution name.

> For example, `s3://aspire-operations/binaries/citeproc-node/citeproc-node-36-849a8c7.tar.gz` implies a hash of `36-849a8c7`.

* Now create a PR for [Puppet](https://github.com/talis/puppet) updating `hieradata/production/roles/tarl-jobs-02.yaml`, `dev.pp`, `local.pp`, `dev-test.pp` and `lab.pp` with the new citeproc version. Merging this change will mean the next time puppet runs on live it will pull the new version.
