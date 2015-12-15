# Background/Context

When you build an application, chances are you have to depend on some other resources built by somebody else. There is a director or naming service that maps or bind name to such resources. Such resources could be an object or simply just location to object. Such services are important because it provides way to expose the those resources to be used and reused. For instance:

 * __DNS__ maps people-friendly names (such as www.google.com) into computer-friendly IP addresses in dotted-quad notation (227.69.175.36)
 * __LDAP__ provide access to hierarchical structural information about users, networks or systems over IP network through url and other attributes names.
 * __NIS (Network Information System) or NIS+__ provides  access to file and application resources through ID and password

So, the common thing is they all are naming systems that binds the name to the object of our interest. Those objects or resources may or may not be on the same host and just be reference to object. No mater where they are naming service provide the lookup service to find such object by name.

The difference is the naming convention each of those naming services has undertaken. For instance:
* __DNS__ uses the dot notation to construct the full domain name. (www.google.com) 
* __LDAP__ uses comma to separate the components while uses key/value pair to distinguish each components. ('cn=Rupesh Bho, o=ComPlus, c=US') .

With such differences, it




 
# What is JNDI?
A java API for naming or directory service for 
# Why is it needed?
# How it works?