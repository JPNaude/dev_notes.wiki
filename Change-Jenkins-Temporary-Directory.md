Sometimes you can end up with a message like this in your Jenkins master node's status page:

``Disk space is too low. Only 0.519GB left on /tmp.``

One possible fix is to change the temporary directory of the master node. This page describes how to do that on Ubuntu 12.04 (or one way at least, could not find another way which actually works)

##### Update the jenkins.conf file

1. vi /etc/init.d/jenkins

Search for the do_start() function and add a JAVA_OPTS variable. Add $JAVA_OPTS directly after $JAVA.
```bash
do_start()
{
    # ...
    # ...
    # --user in daemon doesn't prepare environment variables like HOME, USER, LOGNAME or USERNAME,
    # so we let su do so for us now
    JAVA_OPTS="-Djava.io.tmpdir=/var/lib/jenkins/tmp"
    $SU -l $JENKINS_USER --shell=/bin/bash -c "$DAEMON $DAEMON_ARGS -- $JAVA $JAVA_OPTS $JAVA_ARGS -jar $JENKINS_WAR $JENKINS_ARGS" || return 2
    # ...
    # ...
}
```
##### Restart Jenkins

sudo /etc/init.d/jenkins restart

Now go to the master node's configuration page and the disk space usage would be linked to the new location.
