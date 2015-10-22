# criticalcommons.org portal not loading well

If the site does not respond, ssh to the server and go to /data/ccsite/production


    [root@criticalcommonstwo user]# cd /data/ccsite/production/
    [root@criticalcommonstwo production]#

Make sure all services are RUNNING

    [root@criticalcommonstwo production]# ./bin/supervisorctl status
    cache                            RUNNING   pid 7576, uptime 204 days, 1:28:58
    nginx                            RUNNING   pid 18736, uptime 0:00:02
    ploneftp                         RUNNING   pid 7575, uptime 204 days, 1:28:59
    transcodedaemon                  RUNNING   pid 7573, uptime 204 days, 1:29:00
    uwsgi                            RUNNING   pid 16705, uptime 1:30:53
    worker                           RUNNING   pid 7642, uptime 204 days, 1:28:23
    zeo                              RUNNING   pid 7568, uptime 204 days, 1:29:01
    [root@criticalcommonstwo production]# 

If one or more services are not running, start them with ./bin/supervisorctl start, example

    [root@criticalcommonstwo production]# ./bin/supervisorctl start nginx cache

If services cannot be started, check the logs

    [root@criticalcommonstwo production]# tail -f var/log/*.log

## Usual suspects
* Problem: logs show ExtractionError: Can't extract file(s) to egg cache
The following error occurred while trying to extract file(s) to the Python egg
cache:
  [Errno 13] Permission denied: '/root/.python-eggs'
The Python egg cache directory is currently set to:
  /root/.python-eggs

This is an env variable that is not set correctly


**Solution**: set the variable, stop services and supervisord and restart it

    [root@criticalcommonstwo ~]# cd /data/ccsite/production/
    [root@criticalcommonstwo production]# PYTHON_EGG_CACHE="/data/ccsite/production/var/.python-eggs" && export PYTHON_EGG_CACHE
    [root@criticalcommonstwo production]# ./bin/supervisorctl stop all ; ./bin/supervisorctl shutdown; ./bin/supervisord 

After this is done supervisord should start correctly all services

    [root@criticalcommonstwo production]# ./bin/supervisorctl status