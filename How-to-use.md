## How to Build

  1. git clone https://github.com/SamerW/RootAsRole
  2. cd RootAsRole
  3. sudo sh ./configure.sh
  4. make
  5. sudo make install

## Usage

Usage : sr [-r role | -c command] [-n] [-u user] [-v] [-h]

    -r, --role=role        the capabilities role to assume

    -c, --command=command  launch the command instead of a bash shell

    -n, --no-root          execute the bash or the command without the possibility to increase privilege (e.g.: sudo) and with no special treatment to root user (uid 0)

    -u, --user=user        substitue the user (reserved to administrators and used probably for service managment)

    -i, --info             print the commands the user is able to process within the role and quit

    -v, --version          print the version of RAR

    -h, --help             print this help and quit.

After the installation you will find a file called capabilityRole.xml in the /etc/security directory. You should configure this file in order to define the set of roles and assign them to users or group of users on your system. Once configuration is done, a user can assume a role using the ‘sr’ tool  that is installed with our package.

To edit the configuration file you must first assume the root role using the sr tool. The role root is defined by default with the list of all privileges. To assume the role Root, type in your shell the following command :
`sr -r root`

After that a new shell is opened. This shell contains the capabilities of the role that has been taken by the user. You can then edit capabilityRole.xml file to define your own roles (/etc/security/capabilityRole.xml).

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/assumerootrole.png)

## Example

The advantage of RootAsRole module is that it allows controlling the list of privileges that you use with your programs. The administrator should configure the capabilityRole.xml file to achieve this objective. Here is a typcial example of the configuration file. Here the administrator defines the role1 that contains the privileges cap_net_raw and cap_sys_nice. Users awazan and remi are authorised to assume this role. However, user remi can assume this role only when he runs the programs tcpdump and iptables. user awazan can run any programs with the assumed role because he will get a privileged shell. In addition, members of groups adm , office and secretary can also assume the role role1.

```Xml
    <role name="role1">
      <capabilities>
        <capability>cap_net_raw</capability>
        <capability>cap_sys_nice</capability>
      </capabilities>
      <users>
        <user name="awasan"/>
        <user name="remi">
          <commands>
            <command>/usr/sbin/tcpdump</command>
            <command>/usr/sbin/iptables</command>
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

As you may note, here the user awazan has got a shell with privileges cap_net_raw and cap_sys_nice that are activated.
![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/assumerole1.png)

Another interesting feature of our module is that it allows controlling indirectly the resource on which the privilege will be used. For example,  let's suppose that the administrator wants to let user awazan to use the privilege cap_net_raw only with tcpdump and only on the interface ens160. In this case, the administrator should provide the following configuration file:

```Xml
    <role name="role1">
      <capabilities>
        <capability>cap_net_raw</capability>
        <capability>cap_sys_nice</capability>
      </capabilities>
      <users>
        <user name="awazan">
          <commands>
            <command>/usr/sbin/tcpdump -i ens160</command>
            <command>/usr/sbin/iptables</command>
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

As you see here, user awazan can run tcpdump to sniff the traffic of ens160 interface, but not other interfaces.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/tcpdumparg1.png)

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/tcpdumparg2.png)

It should be noted that when the administrator doesn't precise any arguments with a command, the user can run the command with any option (s)he wants.

#### Conflictual Situations

A conflict may be created when the list of programs defined at the user level is different from the list of programs defined at group level. For exemple, here the list of programs of remi is different from the list of programs for the group secretary that belongs to remi's groups. In this case, the configuration at the user level has more priority and user remi can only run tcpdump and iptables with this role but not printer program. The rational behind this is that we consider that configuration at user level help administrators to add exceptions to the treatment of groups.

For example, suppose that we have edited our configuration file as following:

```Xml
    <role name="role1">
      <capabilities>
        <capability>cap_net_raw</capability>
        <capability>cap_sys_nice</capability>
      </capabilities>
      <users>
        <user name="awazan">
          <commands>
            <command>/usr/sbin/tcpdump</command>
          </commands>
        </user>
        <user name="remi">
          <commands>
            <command>/usr/sbin/tcpdump</command>
            <command>/usr/sbin/iptables</command>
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

User awazan is member of adm group. So here we have conflictual situation because user awazan can run only tcpdump with this role, whereas his group allows him to have a privileged shell. As explained before, we give more priority to configuration of the user awazan. So in this case user awazan will be only able to run tcpdump, although that the other members of his group will be able to have a privileged shell.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/assumerole11.png)

Another conflictual situation can be created between groups. For example, we have edited the configuration file to allow the members of groups adm, awazan and secretary to assume the role role1. No configuration is defined for user awazan. However, user awazan belongs to groups adm and awazan that have conflictual configurations.

```Xml
    <role name="role1">
      <capabilities>
        <capability>cap_net_raw</capability>
        <capability>cap_sys_nice</capability>
      </capabilities>
      <users>
        <user name="remi">
          <commands>
            <command>/usr/sbin/tcpdump</command>
            <command>/usr/sbin/iptables</command>
          </commands>
        </user>
      </users>
      <groups>
        <group name="adm"/>
        <group name="office"/>
        <group name="awazan">
          <commands>
            <command>/usr/sbin/tcpdump</command>
          </commands>
        </group>
        <group name="secretary">
          <commands>
            <command>/usr/bin/printer</command>
            <command>/usr/bin/other</command>
          </commands>
        </group>
      </groups>
    </role>
```

In this case, we designed our module to give the most generous decision. So in this case, the user awazan will get a privileged shell.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/assumerole111.png)

Finally users can be suspended from assuming roles by adding an empty commands attributes. For example, here we suspend the user awazan from assuming the role role1.

```Xml
    <role name="role1">
      <capabilities>
        <capability>cap_net_raw</capability>
        <capability>cap_sys_nice</capability>
      </capabilities>
      <users>
        <user name="awazan">
          <commands>
          </commands>
        </user>
        <user name="remi">
          <commands>
            <command>/usr/sbin/tcpdump</command>
            <command>/usr/sbin/iptables</command>
          </commands>
        </user>
      </users>
      <groups>
        <group name="adm"/>
        <group name="office"/>
        <group name="awazan">
          <commands>
            <command>/usr/sbin/tcpdump</command>
          </commands>
        </group>
        <group name="secretary">
          <commands>
            <command>/usr/bin/printer</command>
            <command>/usr/bin/other</command>
          </commands>
        </group>
      </groups>
    </role>
```

As you may notice, the user awazan is not able to assume role1.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/assumerole1111.png)

### Get the List of available commands (-i option)

A user can know the list of commands that he can use with a role by adding the i option. For example, here the user awazan uses the i option to know the list of commands he can use with the role role1.

```Xml
    <role name="role1">
      <capabilities>
        <capability>cap_net_raw</capability>
        <capability>cap_sys_nice</capability>
      </capabilities>
      <users>
        <user name="awazan">
          <commands>
            <command>/usr/sbin/tcpdump</command>
            <command>/usr/sbin/iptables</command>
          </commands>
        </user>
        <user name="remi">
          <commands>
            <command>/usr/sbin/tcpdump</command>
            <command>/usr/sbin/iptables</command>
          </commands>
        </user>
      </users>
      <groups>
        <group name="adm"/>
        <group name="awazan">
          <commands>
            <command>/usr/sbin/tcpdump</command>
          </commands>
        </group>
        <group name="secretary">
          <commands>
            <command>/usr/bin/printer</command>
            <command>/usr/bin/other</command>
          </commands>
        </group>
      </groups>
    </role>
```

Here user awazan can use with role1 the commands tcpdump and iptables.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/assumerole11111.png)

### No Root mode (-n option)

You have the possibility to launch a full capable shell that doesn't give any special treatment to uid 0. The root user is considered as any other normal user and you can in this case grant him a few privileges in the capabilityRole.xml distributed by our module :

`sr -n -r role1`

We use the secure-bits to provide this functionality. Any set-uid-root program will be run without having any special effect. So in the shell, you can't for example use the ping command without a role that has cap_net_raw privilege. 

Our modules forces the using of -n option when the current user is root. In this case, we are sure that the configuration of the administrator for root user is respected.

For example, lets suppose that the administrator has defined the following configuration for root and awazan users. Linux kernel has a special treatment for the root user. In this case, Linux kernel will give the list of all privileges to root user. We don't want that because we consider that the list of privileges should be distributed based on roles idea and not based on the uid of users. For this reason, we force the using of -n option to deactivate the default behaviour of Linux kernel.

```Xml
<role name="role1">
      <capabilities>
        <capability>cap_net_raw</capability>
        <capability>cap_sys_nice</capability>
      </capabilities>
      <users>
        <user name="root"/>
        <user name="awazan">
          <commands>
            <command>/usr/sbin/tcpdump -i ens160</command>
            <command>/usr/sbin/iptables</command>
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

The root user must use "-n" option to assume a role.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioNoRoot/norootnoption.png).

As you see, the root user obtains only the list of privileges given to him by the administrator.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioNoRoot/privilegeshell.png).

Under this mode, set-uid-root programs will not have the full list of privileges and they can not be launched.

![Screenshot](https://raw.githubusercontent.com/SamerW/RootAsRole/master/doc/scenarioNoRoot/setuidping.png).