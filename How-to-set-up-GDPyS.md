# How to set up GDPyS
Setting up GDPyS is an easy task. However it will require knowledge of the environment you're working with. For this guide, I will be showcasing how to set up GDPyS on a VPS running Ubuntu Server 18.04LTS, Nginx, MySQL and PHPMyAdmin (for convenience). While GDPyS will run on anything that has a MySQL server, this configuration is what I currently have on hand to test and develop GDPyS.

## Requirements

- MySQL Server and Database
- Python 3.6+
- Git

## Downloading the GDPyS Code

This is the simplest step of the entire set up. Go to a directory where you want GDPyS to be cloned (git term for essentially downloaded) and run the command: `git clone https://github.com/RealistikDash/GDPyS.git`. This will download all the GDPyS code and put it into a new folder with the name of GDPyS.

## Setting up the database

The database is where all the data such as accounts and level information are stored. Before anything can be done, the database structure must be imported. The GDPyS database structure is located in the `GDPyS.sql` file. Create a new database. You may name it whatever you want but ensure you remember the name of it. Once that's done, you'll have to import the GDPyS structure file. In PHPMyAdmin, this is done by clicking on the database on the left panel, clicking the import tab, selecting the `GDPyS.sql` file and clicking go.

![Phpmyadmin sql](https://i.imgur.com/OwODkWo.png)

## Getting the Python modules required.
Return to the directory you cloned GDPyS into. In that directory, run either `pip3 install -r requirements.txt` or `pip install -r requirements.txt` based on your configuration. This will install all the required modules for GDPyS to run. 

NOTE: On Linux systems, `python3-pip` has to be installed and on Windows systems, Python has to be added to PATH for this to work.

## Configuring GDPyS

To generate GDPyS configuration file, run GDPyS (`main.py`) for the first time. You GDPyS should quit and say it generated a new configuration file called `config.json`. If you encounter any errors, please ensure you have a Python version over 3.6 and have installed all the modules to that version. Open that configuration file in a text editor of your choice. For this, I will be using `nano`.

![Config example](https://i.imgur.com/ZFNQ1uG.png)

### What do each of the options mean?

- `port` - The web port GDPyS will use. The default value of 80 is ok as long as you don't have anything else running on that port.
- `SQLHost` - The location of the MySQL server host. Use the default of localhost if the SQL server is running on the same server as GDPyS.
- `SQLUser` - The username of the MySQL user that has access to the GDPyS database.
- `SQLDatabase` - The name of the MySQL database with the GDPyS structure.
- `Chest1Wait` - The time (in minutes) required for players to wait between opening chest 1.
- `Chest2Wait` - The time (in minutes) required for players to wait between opening chest 2.
- `CronThreadDelay` - The time (in minutes) between automatic cron being ran.
- `LocalServer` - Enable only if running the server on localhost and you only want to access it from localhost.
- `LegacyPasswords` - Enable to use passwords in the style of Cvolton's GMDPrivateServer (may be deprecated soon in favour of password versions).
- `MaxAccsPerIP` - The max accounts allowed to be registered on an IP.
- `BannedLevelsHidden` - The levels of banned players will be hidden from search.
- `CheatlessAC` - Global toggle for the Cheatless Anticheat. If set to false, all anticheat methods will be turned off.
- `CheatlessExtremeDemonMinAttempts` - Minimum attempt count required for passing an extreme demon not to ban you.
- `CheatlessScoreCheck` - Run checks on submitted scores to check if they are valid.
- `CheatlessCronChecks` - Run anticheat checks on cron thread.
- `CheatlessMaxStars` - Max star count a user is allowed to have before being banned.

Adjust all of the values to your preference.

## Optional NGINX config

Any multi-purpose server will have either Nginx or Apache running to proxypass and handle all domains. I have Nginx running on my server and proxypass GDPyS to a sub-domain of mine. Here is an example of a config. It is flawed however as all IPs are not forwarded correctly.

Open `/etc/nginx/nginx.conf` in a text editor of your choice and add the following into the http config:

```
server{
        server_name devvgdpys.ussr.pl;
        location / {
                proxy_set_header Host $host;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto https;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_pass http://localhost:8090;
        }
}
```
Replace the server_name with the domain you want to use and localhost:8090 with localhost: + the port you are using.

## Enjoy GDPyS

And that is all you need to get GDPyS up and running! Run GDPyS and enjoy a fast, advanced GDPS!
