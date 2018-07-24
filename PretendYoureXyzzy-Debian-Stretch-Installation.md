**Before you ask, YES, this will also run on Raspbian Stretch as well.**
However, I would not install it on anything less than a Pi 2B, since the Pi B 512 and the Pi Zero/Zero W are single-core. it WILL work on these however, if you have one to do it with and nothing else. it will be slow to start and will run normally after about a 10 minute wait period, in my testing.

**Note that you may end up in maven dependency hell; you are on your own for how to solve this, but the maven central repository has all the files required, just need to download both the POM and JAR files as needed. if the POM exists but not a JAR, also download the biggest file aside from the POM in the directory given for the "show all" link on the repo page. **

The build recipe and prereq files for maven do require maven2, so it has been substituted here instead, however, one might be able to get away with doing "sudo apt install maven" in place of "maven2" below if that helps the issue any.

So, here we go, let's get on with it!

#### Installing prerequisites

<pre>
$ sudo apt update
$ sudo apt install default-jdk
</pre>

#### Downloading the source and getting it ready

<pre>
$ git clone https://github.com/ajanata/PretendYoureXyzzy.git
$ cd PretendYoureXyzzy
$ mv "build.properties.example" "build.properties"
</pre>

now you might want to edit build.properties a bit:

<pre>
$ nano build.properties
</pre>

on line 13; you might want to add your own IP adress in order to be able to reach admin.jsp.

<pre>
pyx.admin_addrs=ADD.YOUR.IP.ADRESS,127.0.0.1,0:0:0:0:0:0:0:1
</pre>

you need to uncomment line 61 to 63 and comment 65 to 68.

<pre>
60 # for production use, use postgres
61 hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
62 hibernate.driver_class=org.postgresql.Driver
63 hibernate.url=jdbc:postgresql://localhost/cah
64
65 # for local use, you can also use sqlite
66 # hibernate.dialect=net.socialgamer.cah.hibernate.SqliteDialect
67 # hibernate.driver_class=org.sqlite.JDBC
68 # hibernate.url=jdbc:sqlite:pyx.sqlite
</pre>

then you need to set your password on line 72:

<pre>
# these likely need specified even with sqlite, even though they don't matter
hibernate.username=pyx
hibernate.password=PASSWORDHERE
</pre>
Ctrl-O , press enter to save, and then Ctrl-X to exit.

Now we need to fix the dependency for postgresql later so it uses an up-to-date pom/jar.

<pre>
$ nano pom.xml
</pre>

Find this area of the file:

<pre>
> ` <dependency>`
>       `<groupId>postgresql</groupId>`
>       `<artifactId>postgresql</artifactId>`
>       `<version>8.4-702.jdbc3</version>`
>   `</dependency>`
</pre>

and change it to

<pre>
`    <dependency>`
      `<groupId>org.postgresql</groupId>`
      `<artifactId>postgresql</artifactId>`
      `<version>42.2.4</version>`
    `</dependency>`
</pre>

Ctrl-O , press enter to save, and then Ctrl-X to exit.

#### Setting up the Tomcat8 Server, also a prerequisite! Huzzah!
This software was written with Tomcat7 in mind. This does not exist on Debian Stretch. Tomcat8 is the next best thing, and Xyzzy works fine running atop this, in my testing... So we'll use that instead.

<pre>
$ sudo apt install tomcat8 tomcat8-admin
</pre>

once all the installations have finished you will need to stop the tomcat service

<pre>
$ sudo service tomcat8 stop
</pre>

next, you have to edit users file in order to add yourself an administrator account

<pre>
$ sudo nano /etc/tomcat8/tomcat-users.xml
</pre>

there, you might see tomcat-users tag. You need to add the following line inside of that tag, obviously replacing username and password with something you are comfortable with.


```<user username="admin" password="password" roles="manager-gui,admin-gui"/>```

Ctrl-O , press enter to save, and then Ctrl-X to exit.

#### Setting up the PostgreSQL

now we need to install PostgreSQL for our database.

<pre>
$ sudo apt install postgresql
</pre>

switch to the just-made 'postgres' user:

<pre>
$ sudo -i -u postgres
</pre>

Then run the following by order, don't forget to replace information (username and password in build.properties should match these):

<pre>
createdb cah
psql template1
CREATE USER pyx WITH PASSWORD 'PASSWORDHERE';
GRANT ALL PRIVILEGES ON DATABASE "cah" to pyx;
alter role pyx superuser;
\q
exit
</pre>

now, you finally can import the cah_cards.sql file:

<pre>
$ psql -h localhost -d cah -U pyx -f cah_cards.sql
</pre>

#### Building and running the source

you need to install Maven package in order to build the source code

<pre>
$ sudo apt install maven2
</pre>

after the installation is done, it's time to build and run it


<pre>
$ mvn clean package war:war -Dmaven.buildNumber.doCheck=false -Dmaven.buildNumber.doUpdate=false
</pre>

you will get a file called *ZY.war* inside of the *target* folder.

at this point, you need to start the tomcat service back up.

<pre>
$ sudo service tomcat8 start
</pre>

afterwards, you need to go to: http://localhost:8080/manager/html/

login with information you set when you were editing the ```tomcat-users.xml``` file.

Then deploy the ```ZY.war```

last thing to do is restarting the tomcat service:

<pre>
$ sudo service tomcat8 restart
</pre>


then all you have to do is, go to:

http://localhost:8080/ZY/game.jsp



### A NOTE ABOUT THE "alter role pyx superuser;" COMMAND FOR POSTGRESQL
What I'm understanding is that this is needed for the postgresql db user to attain superuser rights. This seems inherently dangerous. There must be some better way to do this.
The guide this is copied from ([This one!](https://gist.github.com/beminee/e1670f449d82c96bac55107c9c37da00)) seems to have half the set-up done as the root user, again, something very troubling and with no sense of security in mind. this is likely why this command is needed here, so that the db can be accessed by a normal non-root user.

YOU FOLLOW AND RUN THESE COMMANDS AT YOUR OWN RISK. The server that runs from this will still be susceptible to the same kind of exploits that the prime PretendYoureXyzzy servers fell from, prompting the writing of this guide in the first place.  