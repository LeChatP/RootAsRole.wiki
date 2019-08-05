## Why our module is better than sudo, su and setuid-root programs

Linux is not yet a full privileged system. It has a special treatment for the root user. Whenever a process has in its effective uid the value 0, it will be given the the whole list of root privileges. Sudo, su and setuid-root bit give the possibility to programs to have an effective uid equal to 0. Thus, these programs are run with the full list of root privilege, although that these programs need only one part of these privileges. Thus, the traditional approach of Linux administration breaks the principle of the least privilege that ensures that a process must have the least privileges necessary to perform its job.

However, one can use our module to obtain similar results to su and sudo commands:

   1. 'sr -r root' is equivalent to 'su' command, as it permits to obtain a privileged shell with the full list of root privileges.

   2. 'sr -r root -c command' is equivalent to 'sudo command', as it permits to run a command with the full list of root privileges.

Sudo and su commands come with the bit s  set by default.  The bit s (setuid bit) allows a user to run a program with the privileges of program's owner. If the owner of these commands/tools is root, then any user can run these programs with the root's privileges. In Linux, different other basic commands have the bit s by default, such as ping, passwd and mount commands. In addition, many third party tools may require the activation of this bit for their tools. Having the bit s set in an executable is dangerous especially  when these tools provide users with a shell or allow them to execute arbitrary commands. For example, the command find comes with "-exec" option that allows us to be root:

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/rootfindcommand1.png)

Using our module, an administrator can define a role that contains only the privileges needed by find command. Also the administrator can limit the use of some options of this command so that the user can not use "-exec" option. 

One can remove the bit s from Linux executables and use our module to run them securely. However, this will not work for all of them because some of these commands are coded to check the uid 0 and not the privileges. This is the case of passwd. In fact, passwd checks whether the real uid is 0 or not. When the real uid is 0 (i.e. process run by root user) the programs allows the root user to change the passwords of any user. When the real uid is not 0, then the user can change only his own password (for more information check the source code of passwd and especially the variable amroot https://github.com/shadow-maint/shadow/blob/master/src/passwd.c). Passwd program must be thus modified to allow any user who has the convenient privilege to modify the passwords of other users. For example, an administrator may give the privilege cap_dac_override to user awazan only to modify the passwords other users by limiting the use of this privilege to passwd program.

Lets remove the bit s from ping because ping is privilege-aware program. Interestingly, ping's code source has a function called limit_capabilites() (https://github.com/iputils/iputils/blob/master/ping.c). It uses this function to remove the list of root privileges that it doesn't need ( ping needs only cap_net_raw capability). However, not all programs are coded correctly with regards the use of root privileges. Administrators can use our module to secure the execution of programs regardless of the quality of their code.

Lets show how we can remove the bit s from ping program and use our module to run ping program securely:

   1. assume the role root using the sr tool

   2. check the ping has the bit s

      ![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/checkbitsping.png)

   3. remove the bit s from ping using the command chmod

      ![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/removebitsping.png)

   4. quit our privileged shell and  check that you can not use any more the ping program.

      ![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/wihtoutbitsping.png)

   5. re-assume the role root to configure our capabilityRole.xml file so that the user awazan can use ping program. Here is the new configuration file.

      ```Xml
         <role name="role1">
            <capabilities>
            <capability>cap_net_raw</capability>
            </capabilities>
            <users>
            <user name="root"/>
            <user name="awazan">
               <commands>
                  <command>/bin/ping</command>
               </commands>
            </user>
            </users>
            <groups>
            <group name="adm"/>
            <group name="office"/>
            <group name="secretary">
               <commands>
                  <command>/usr/bin/printer</command>
                  <command>/usr/bin/other</command>
               </commands>
            </group>
            </groups>
         </role>

   6. User awazan assume the role1 with the "-c" option to run ping program.

      ![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/workping.png)

It works!

## Why our module is better than setcap and pam_cap.so

We give here several scenarios that illustrate why our module is better than setcap and pam_cap.so. 

### Scenario 1: running privileged scripts

A user contacts his administrator to give him a privilege that allows him running an HTTP server that is developed using Python. His script needs the privilege CAP_NET_BIND_SERVICE to bind the server socket to 80 port.  Without our module, the administrator has two solutions: (1)  Use setcap command to inject the privilege into Python interpreter or (2) use pam_cap.so to attribute the CAP_NET_BIND_SERVICE to the user and then inject this privilege in the inheritable and effective sets of the interpreter. Both solutions have security problems because in the case of option (1), the Python interpreter can be used by any another user with the attributed privilege. In the case of option (2) other python scripts run by the legitimate user will get the same privilege.

Here is a simple python script that needs to bind a server on the port 80 [9] (the user running the script needs CAP_NET_BIND_SERVICE to do that).

```Python
   import SimpleHTTPServer
   import SocketServer

   PORT = 80

   Handler = SimpleHTTPServer.SimpleHTTPRequestHandler

   httpd = Socker.TCPServer(("",PORT), Handler)

   print "serving at port", PORT
   httpd.serve_forever()
```

If we try to execute the script without any privilege, we get the expected 'Permission denied'.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioPython/pythonpermissiondenied.png)

The first solution consists in using the setcap command in order to attribute the cap_net_bind_service capability to the python interpreter. Doing this create a security problem; now users present in the same system have the same privilege.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioPython/solutionWithSetcap.png)

The second solution is to use pam_cap.so module, as follows:

The administrator sets cap_net_bind_service in the /etc/security/capability.conf file (pam_cap's configuration file).

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioPython/capConf.png)

As you see, the inheritable set of the shell has now the new capability.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioPython/bashPamCap.png)

The administrator has to use setcap command to inject cap_net_bind_service in the Effective and Inheritable set of the interpreter. After that the user can run the script.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioPython/WithPamCap.png)

However, in this case all scripts run by the same user will have the same privilege :(

Our solution provides a better alternative. Suppose that the capabilityRole.xml contains the following configuration:

```Xml
    <role name="role1">
      <capabilities>
        <capability>cap_net_bind_service</capability>
      </capabilities>
      <users>
        <user name="root"/>
        <user name="awazan">
          <commands>
            <command>python /usr/local/Users/awazan/server.py</command>
          </commands>
        </user>
      </users>
      <groups>
        <group name="adm"/>
        <group name="office"/>
        <group name="secretary">
          <commands>
            <command>/usr/bin/printer</command>
            <command>/usr/bin/other</command>
          </commands>
        </group>
      </groups>
    </role>
```

Then the user needs only to assume role1 using our sr tool and then run his (her) script. (S)he can use other shell to run the other non-privileged scripts.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioPython/pythonserverwork.png)

Suppose that the administrator wants to ensure that his user will run his http server script only on port 80 and not any port. The administrator will ask his user to modify his web server script to take the port number as an argument. Thus the new code will be as following:

```Python
#!/usr/bin/python2.7
import SimpleHTTPServer
import SocketServer
import sys,getopt

PORT = ''

try:
   opts, args = getopt.getopt(argv,"p:",["portnumber="])
except getopt.GetoptError:
   print 'server.py -p <portnumber>'
   sys.exit(2)
for opt, arg in opts:
   if opt == '-p':
      PORT= int(arg)

Handler = SimpleHTTPServer.SimpleHTTPRequestHandler

httpd = Socker.TCPServer(("",PORT), Handler)

print "serving at port", PORT
httpd.serve_forever()
if __name__ == "__main__":
   main(sys.argv[1:])
```

After that the administrator will re-edit the capabilityRole.xml file to include the port argument as follows:

```Xml
    <role name="role1">
      <capabilities>
        <capability>cap_net_bind_service</capability>
      </capabilities>
      <users>
        <user name="root"/>
        <user name="awazan">
          <commands>
            <command>python /usr/local/Users/awazan/server.py -p 80</command>
          </commands>
        </user>
      </users>
      <groups>
        <group name="adm"/>
        <group name="office"/>
        <group name="secretary">
          <commands>
            <command>/usr/bin/printer</command>
            <command>/usr/bin/other</command>
          </commands>
        </group>
      </groups>
    </role>
```

As you see, the user will be able then to run his script on port 80 and not any other port.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioPython/runscriptwithp80.png)

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioPython/runscriptwithp90.png)

### Scenario 2: LD_PRELOAD

Suppose a developer wants to test a program that (s)he has developed in order to reduce the downloading rate on his server. The developer should use the LD_PRELOAD environment variable to load his shared library that intercepts all network calls made by the servers’ processes. With the current capabilities tools, the administrator of the server can use setcap command or pam_cap.so to give the developer the capability cap_net_raw. However, the developer cannot achieve his test because, for security reasons, LD_PRELOAD doesn't work when capabilities are set in a binary file.

This is an example program which tries to open a raw socket (cap_net_raw needed) [10]:

```C
/*
* A simple client that open a socket
*/

#include <stdio.h>
#include <sys/socket.h>
#include <netinet/tcp.h> //Provides declarations for tcp header
#include <netinet/ip.h> //Provides declarations for ip header

int main(int argc, char *argv[]){
   int sockfd;

   //Create socket and check for error
   if((sockfd = socket(AF_INET, SOCK_RAW, IPPROTO_TCP)) < 0)
   {
      perror("Error : could not create socket\n");
      return 1;
   }else{
      printf("Socket successfully created\n");
   }
   return 0;
}
```

This is the code that tries to intercept the socket() call [10].

```C
/*
* A simple socket hook which calls the original socket library
*/

#define _GNU_SOURCE
#include <stdio.h>
#include <sys/socket.h>
#include <dlfcn.h>

int (*o_socket)(int,int,int);

int socket(int domain, int type, int protocol){
   //find the next occurence of the socket() function
   o_socket = slsym(RTLD_NEXT, "socket");

   if(o_socket == NULL)
   {
      printf("Could not find the next socket() function occurence");
      return -1;
   }

   printf("socket() call intercepted\n");

   //return the result of the call to the original C socket() function
   return o_socket(domain,type,protocol);
}
```

As we can see, we need the capability cap_net_raw to open this socket.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/socketWithoutWithSetcap1.png)

But, when the LD_PRELOAD is configured, Linux kernel disables the interception of socket() call. The following figure shows how the interception works correctly after having removed the capability from the binary file (setcap -r), and not correctly when the capability is re-added to the binary file.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/preloadWithoutWithSetcap1.png)


```Xml
         <role name="role1">
            <capabilities>
            <capability>cap_net_raw</capability>
            </capabilities>
            <users>
            <user name="awazan"> </user>
            </users>
         </role>
```

With our module, no need to set the capability in the binary file: you can open the socket and intercept the connection.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/preloadWithRole1.png)

### Scenario 3

an administrator wants to attribute a user the privilege to run an apache server. Without our module, the administrator can use either setcap command to inject the necessary privilege in the binary of apache server (option1) or use pam_cap.so module and setcap command (option2). Both options have problems: All systems' users will get this privilege in the case of option 1 and the configuration of the binary apache will be lost after updating the apache package (option 1 and 2).

To achieve this objective using our module, the administrator should follow these steps:

   1. Grant the privilege cap_bet_bind_service, cap_dac_override to the user by editing capabilityRole.xml file. Note that cap_dac_override is not mandatory if the administraor changes the ownership of the log files.

   2. Define a script (lets call it runapache.sh) that has the following commands: 

      ```sh
          source /etc/apache2/envvars
          /usr/sbin/apache2
      ```

   3. User can assume the role and run the apache service using the command sr:

      ```sh
          sr -r role1  -c 'runapache.sh'
      ```

   4. Verify that the apache process has only the cap_net_bind_service and cap_dac_override in its effective using this command:

      ```sh
          cat /proc/PID/status
      ```

### Scenario 4

Two developers create a shared folder in which they stored a common program that they develop together. This program requires cap_net_raw privilege. The developers have to mount their shared folder using NFS v3.  This scenario is not feasible with the current tools because NFS v3 doesn’t support extended attributes. 

### Service Management Scenario

An administrator wants to launch a set of services like apache and ssh by giving them only the privileges that they need. (S)he may use the command setcap or pam_cap.so to define the necessary privileges in the binary of each service. However all configuration will be lost after updating their respective packages.

To launch the apache service using our module, the administrator should follow these steps:

   1. Grant the privilege cap_bet_bind_service to the user by editing capabilityRole.xml file,

   2. Define a script (lets call it runapache.sh) that has the following commands:

        ```sh
        source /etc/apache2/envvars
        /usr/sbin/apache
        ```

   3. As a root, run the following command:

        ```sh
            sr -r role1 -u apacheuser -n -c 'runapache.sh'
        ```

   4. Verify that the apache process has only the cap_net_bind_service in its effective using this command: 

        ```sh
          cat /proc/PID/status
        ```