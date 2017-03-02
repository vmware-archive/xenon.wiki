# Starting a Xenon Host

## Xenon Host Command Line parameters

Following are the optional parameters that can be passed to Xenon host.


   * **--sandbox** *&lt;path&gt;*
File directory path used to store service state.

   * **--peerNodes** *&lt;node list&gt;*
Comma separated list of one or more peer nodes to join through Nodes
must be defined in URI form, e.g `--peerNodes=http://192.168.1.59:8000,http://192.168.1.82`

   * **--publicUri** *&lt;uri&gt;*
Optional public URI the host uses to advertise itself to peers. If its
not set, the bind address and port will be used to form the host URI.

   * **--port** *&lt;port&gt;*
HTTP port

   * **--securePort** *&lt;port&gt;*
HTTPS port to use for secure communication. Either HTTP port or HTTPS port can be provided.

   * **--sslClientAuthMode** *&lt;mode&gt;*
SSL client authorization mode. Valid modes are `NONE`, `WANT` and `NEED`. Default is NONE. 

   * **--keyFile** *&lt;file path&gt;*
File path to key file(PKCS#8 private key file in PEM format)

   * **--keyPassphrase** *&lt;passphrase&gt;*
Key passphrase.

   * **--certificateFile** *&lt;file path&gt;*
File path to certificate file.

   * **--bindAddress** *&lt;address&gt;*
Network interface address to bind to.

### Passing command line arguments to the Xenon Host

Command line arguments can be passed to Xenon host by calling `initialize` method. Following is the example.

```java
    public static void main(String[] args) throws Throwable {
        ServiceHost h = new ServiceHost();
        h.initialize(args);
        ...
    }
```
## JVM Parameters

When starting Xenon based application, there are some JVM parameters you should tweak to adopt JVM to your application needs in production.

   * **_-Xmx_**&lt;heap size&gt;[g|m|k]
Limit the maximum memory allocation pool for the JVM process. To avoid dynamic heap resizing and lags, we explicitly specify minimal and maximal heap size.

   * **_-Xms_**&lt;heap size&gt;[g|m|k]
Allocate initial memory allocation pool for the JVM process. To avoid dynamic heap resizing and lags, we explicitly specify minimal and maximal heap size.

   * **_-XX:+UseConcMarkSweepGC_**
> The Concurrent Mark Sweep (CMS) collector is designed for applications that prefer shorter garbage collection pauses and that can afford to share processor resources with the garbage collector while the application is running. Typically applications that have a relatively large set of long-lived data (a large tenured generation) and run on machines with two or more processors tend to benefit from the use of this collector. However, this collector should be considered for any application with a low pause time requirement. The CMS collector is enabled with the command-line option -XX:+UseConcMarkSweepGC.

   * **_-XX:MaxMetaspaceSize_**=&lt;metaspace size&gt;[g|m|k]
Metaspace contains the Java objects associated with classes and interned strings.. Metaspace size in Java VM 8 can grow without limits, but for the sake of system stability it makes sense to limit it with some finite value. 

   * **_-XX:+HeapDumpOnOutOfMemoryError_**
   * **_-XX:HeapDumpPath_**=&LT;path to dump&GT;\`date\`.hprof
If your application can crash because of out of memory error, then it is better to have above two options enabled to get heap dump for investigation instead of waiting for another repro. 

## Docker
When running Xenon application in a container, make sure you mount the Xenon sandbox directory to a persistent volume so that your data can persist between container restarts.

```bash
docker run -it \
           -v /data/xenon:/data/xenon \
           myXenonApp \
           java -jar myXenonApp-1.0.jar --sandbox=/data/xenon
```

Above example command mounts `/data/xenon` directory from host machine into the container and pass it as `sandbox` command line parameter to the Xenon java application.
