The sandbox is applied automatically when Leikr is ran by one of the scripts in the release zip, or if you run `java -jar Leikr-x.x.x.jar`

If you'd like to purposely run without a sandbox, you can add the parameter `insecure` to either the scripts or when you run from a terminal. 

The sandbox is just a Java Security Policy which attempts to restrict Leikr to only be able to access its own directory and files. This way, if you run a program from another untrusted user, and it happens to attempt something fishy, it won't be able to do it to anything outside of your Leikr directories. 