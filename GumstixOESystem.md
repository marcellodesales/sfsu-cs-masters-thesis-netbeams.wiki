
 # Gumstix
  # Hardware Components
  # Physical Setup
 # Build Machine (Gentoo)
   # Requisite Software 
   # Building the Basic Image
   # Building the OE Packages
 # Gumstix System Software Installation
   # Flashing the Rootfs and Kernel Images
   # Installing Classpath and JamVM OE Packages
    # Running ipkg
 # Gumstix Application Software Installation
    # Installing Knopflerfish
    # Running HelloWorld Bundle
 # Build Errors that Occurred
    # Basename: missing operand
    # Perl: undefined symbol: PL_op_mutex
    # Javac: invalid flag: -1.5
    # Ecj Error: "java.lang.OutOfMemoryError: Java heap space"

## Gumstix 

### Hardware Components 

Gumstix hardware components were purchased from [http://www.gumstix.com Gumstix.com] in a prepackaged kit called a [http://www.gumstix.com/store/catalog/product_info.php?products_id=201 starter pack]. A [http://gumstix.com/store/catalog/product_info.php?cPath=28&products_id=200 2GB MicroSD memory card] was purchased separately since a card is not included in the pack.

 * 1 x gumstix verdex XM4
 * 1 x console-vx
 * 1 x netmicroSD-vx
 * 1 x USB Gender Changer
 * 1 x serial null-modem cable
 * 1 x Screws and Spacers kit
 * 1 x 5.0 volt power adapter
 * 1 x USB cable

||[http://netbeams.googlecode.com/svn/wiki/Gumstix_components.jpg]||
||starter pack + 2GB MicroSD memory card||

### Physical Setup 

Using the Screws and Spacers kit included in the starter pack, the verdex XM4 motherboard was attached to the console-vx and netmicroSD-vx expansion boards. All three boards were connected so that the netmicroSD-vx sat on top of the verdex motherboard with the console-vx board underneath.

The gumstix apparatus comes with an embedded Linux distribution already installed along with a dhcp-like client.  When connected via Ethernet an ip address is automatically configured if a DHCP server exists on the network.  A secure shell clone also runs be default, so you can log into the gumstix as root using the default password.

||[http://netbeams.googlecode.com/svn/wiki/Gumstix_3boards.jpg]||
||motherboard and expansion boards||

For console access, connect the serial null modem cable from the RS-232 9pin male port on the build machine to the MIDDLE of the three 3 RS-232 ports (miniDIN8 connectors) on the console-vx board.  This is important.  I couldn't get any input from the other two ports.

||[http://netbeams.googlecode.com/svn/wiki/Gumstix_fullconnect.jpg]||
||RS-232 console connection||

## Build Machine (Gentoo) 

My Gentoo Linux (2.6.22-gentoo-r9) machine was used to build the basic gumstix image from scratch. 

### Requisite Software 

Make sure [http://www.gumstix.net/Documentation/view/Getting-started/Setting-up-a-build-environment/109.html this list of software] is already installed as well as the following:

 * subversion
 * g++
 * autoconf
 * bison
 * byacc
 * zlib-devel
 * flex
 * perl
 * kermit

Don't forget to `emerge virtual/jdk` if Sun's JDK doesn't already exist on your system. On my system the latest (1.6.0_06) was installed.

### Building the Basic Image 

Download the Open Embedded (OE) sources via subversion and configure your build environment by following the directions [http://www.gumstix.net/Software/view/Getting-started/Setting-up-a-build-environment/111.html here]. 

Once done, run [http://bitbake.berlios.de/manual/ bitbake].

```
$ bitbake gumstix-basic-image
```

If there are no errors, this compilation may take 4-5 hours (however your mileage may vary). Give yourself adequate time for troubleshooting errors that may pop up.  It could take hours to track down the cause.

Once the build is completed, the root filesystem and kernel image files will have been created.

```
teresa@kaos ~ $ cd ~/gumstix/gumstix-oe/tmp/deploy/glibc/images/gumstix-custom-verdex
 
teresa@kaos ~/gumstix/gumstix-oe/tmp/deploy/glibc/images/gumstix-custom-verdex $ ls
Angstrom-gumstix-basic-image-glibc-ipk-2007.9-test-20080713-gumstix-custom-verdex.rootfs.jffs2
Angstrom-gumstix-basic-image-glibc-ipk-2007.9-test-20080713-gumstix-custom-verdex.rootfs.tar.gz
gumstix-basic-image-gumstix-custom-verdex.jffs2
gumstix-basic-image-gumstix-custom-verdex.tar.gz
modules-2.6.21-r1-gumstix-custom-verdex.tgz
uImage-2.6.21-r1-gumstix-custom-verdex.bin
```

The actual rootfs file name is too long so conveniently use the gumstix-basic-image-gumstix-custom-verdex.jffs2 file.  The kernel image file is uImage-2.6.21-r1-gumstix-custom-verdex.bin.

### Building the OE Packages 

Classpath and jamvm are built as OE packages.

Make sure to install Eclipse's ecj compiler.  Classpath is compiled with options only available with ecj.

```
kaos ~ # emerge eclipse-ecj
```

Continue with the classpath and jamvm OE package build.

```
teresa@kaos ~/gumstix/gumstix-oe $ bitbake classpath
teresa@kaos ~/gumstix/gumstix-oe $ bitbake jamvm
```

## Gumstix System Software Installation 

### Flashing the Rootfs and Kernel Images 

Once the rootfs and kernel image files have been built, they must be transferred to the Verdex motherboard via kermit.
Follow [http://www.gumstix.net/Software/view/Getting-started/Quick-start/111.html these instructions at the bottom of this page] for making a serial connection using kermit VERY CAREFULLY.  

In fact it's better to cut-and-paste the kermit command-line instructions to avoid image corruption.

Once done and you're back at the U-boot prompt, boot the gumstix into the newly flashed image and log in.

### Installing Classpath and JamVM OE Packages 

After building Classpath and JamVM, their associated package files can be found in the ~/gumstix/gumstix-oe/tmp/deploy/glibc/ipk/armv5te directory.

Here is the list of Classpath packages.

```
teresa@kaos ~/gumstix/gumstix-oe/tmp/deploy/glibc/ipk/armv5te $ ls -al classp*
-rw-rw-r-- 1 teresa teresa 8506026 Jul 13 17:33 classpath-common_0.96.1-r2_armv5te.ipk
-rw-rw-r-- 1 teresa teresa   70472 Jul 13 17:33 classpath-dbg_0.96.1-r2_armv5te.ipk
-rw-rw-r-- 1 teresa teresa   12540 Jul 13 17:33 classpath-dev_0.96.1-r2_armv5te.ipk
-rw-rw-r-- 1 teresa teresa   69124 Jul 13 17:33 classpath-doc_0.96.1-r2_armv5te.ipk
-rw-rw-r-- 1 teresa teresa  557324 Jul 13 17:33 classpath-examples_0.96.1-r2_armv5te.ipk
-rw-rw-r-- 1 teresa teresa    5966 Jul 13 17:33 classpath-gconf_0.96.1-r2_armv5te.ipk
-rw-rw-r-- 1 teresa teresa   70892 Jul 13 17:33 classpath-gtk_0.96.1-r2_armv5te.ipk
-rw-rw-r-- 1 teresa teresa   15984 Jul 13 17:33 classpath-tools-doc_0.96.1-r2_armv5te.ipk
-rw-rw-r-- 1 teresa teresa  653908 Jul 13 17:33 classpath-tools_0.96.1-r2_armv5te.ipk
-rw-rw-r-- 1 teresa teresa  100396 Jul 13 17:33 classpath_0.96.1-r2_armv5te.ipk
```

And the list of JamVM packages.

```
teresa@kaos ~/gumstix/gumstix-oe/tmp/deploy/glibc/ipk/armv5te $ ls -al jam*
-rw-rw-r-- 1 teresa teresa  48336 Jul 13 18:11 jamvm-dbg_1.5.0-r0_armv5te.ipk
-rw-rw-r-- 1 teresa teresa   4300 Jul 13 18:11 jamvm-dev_1.5.0-r0_armv5te.ipk
-rw-rw-r-- 1 teresa teresa 182036 Jul 13 18:11 jamvm_1.5.0-r0_armv5te.ipk
```

All Classpath and JamVM packages were transferred via scp.

Only the following files were needed for Classpath and JamVM to run so these were copied over:

 * classpath-common_0.96.1-r2_armv5te.ipk
 * classpath-dev_0.96.1-r2_armv5te.ipk
 * classpath_0.96.1-r2_armv5te.ipk
 * jamvm_1.5.0-r0_armv5te.ipk


Next, log into the gumstix and edit /etc/ipkg.conf by adding the line "dest microsd /media/card/".
As a convenience, this file allows you to specify an alias to stand in place of an absolute pathname.  In this case, "microsd" stands for the microSD media card that's mounted as a file system, providing an extra 2GB of space.

Below is the resulting file after the edit.

```
root@gumstix-custom-verdex:/etc$ cat ipkg.conf
# Must have one or more source entries of the form:
#
#   src <src-name> <source-url>
#
# and one or more destination entries of the form:
#
#   dest <dest-name> <target-path>
#
# where <src-name> and <dest-names> are identifiers that
# should match [a-zA-Z0-9._-]+, <source-url> should be a
# URL that points to a directory containing a Familiar
# Packages file, and <target-path> should be a directory
# that exists on the target system.

# Proxy Support
#option http_proxy http://proxy.tld:3128
#option ftp_proxy http://proxy.tld:3128
#option proxy_username <username>
#option proxy_password <password>

# Offline mode (for use in constructing flash images offline)
#option offline_root target

dest root /
dest microsd /media/card/
lists_dir ext /var/lib/ipkg
```

#### Running ipkg 

Next, add Classpath and JamVM using the ipkg utility.

```
root@gumstix-custom-verdex:/media/card$ ipkg update
root@gumstix-custom-verdex:/media/card$ ipkg -d microsd classpath-common_0.96.1-r2_armv5te.ipk
root@gumstix-custom-verdex:/media/card$ ipkg -d microsd classpath-dev_0.96.1-r2_armv5te.ipk
root@gumstix-custom-verdex:/media/card$ ipkg -d microsd classpath_0.96.1-r2_armv5te.ipk
root@gumstix-custom-verdex:/media/card$ ipkg -d microsd jamvm_1.5.0-r0_armv5te.ipk
```

I ran `ipkg-link` to create symbolic links from the root filesystem (i.e. /usr/bin/) to the  microSD card (i.e. /media/card/usr/bin).

```
root@gumstix-custom-verdex:/media/card$ ipkg-link mount /media/card 
```

## Gumstix Application Software Installation 

### Installing Knopflerfish 

Next, transfer the Knopflerfish jarfile to the gumstix via scp and install it.

```
root@gumstix-custom-verdex:/media/card$ java -jar knopflerfish_osgi_2.1.0.jar -batch
```

### Running HelloWorld Bundle 

Now, transfer the previously compiled and packaged Knopflerfish bundle jarfile to the gumstix.  I initially created a projects/build directory to store all final bundles.  

In this case, the bundle (simplebundle.jar) was scp'd over and executed within the framework.

```
root@gumstix-custom-verdex:/media/card/knopflerfish_osgi_2.1.0/knopflerfish.org/osgi$ java -jar
framework.jar -xargs minimal.xargs
Knopflerfish OSGi framework, version 4.0.7
Copyright 2003-2008 Knopflerfish. All Rights Reserved.

See http://www.knopflerfish.org for more information.
Loading xargs file /media/card/knopflerfish_osgi_2.1.0/knopflerfish.org/osgi/minimal.xargs
Removed existing fwdir /media/card/knopflerfish_osgi_2.1.0/knopflerfish.org/osgi/fwdir
Installed: file:jars/log/log_api-2.0.0.jar (id#1)
Installed: file:jars/console/console_api-2.0.0.jar (id#2)
Installed and started: file:jars/cm/cm_api-2.0.0.jar (id#3)
Installed and started: file:jars/log/log-2.0.0.jar (id#4)
Installed and started: file:jars/console/console-2.0.0.jar (id#5)
Installed and started: file:jars/consoletty/consoletty-2.0.0.jar (id#6)
Installed and started: file:jars/frameworkcommands/frameworkcommands-2.0.0.jar (id#7)
Installed and started: file:jars/logcommands/logcommands-2.0.0.jar (id#8)
Installed and started: file:jars/useradmin/useradmin_api-2.0.0.jar (id#9)
> Framework launched

> install /media/card/projects/build/simplebundle.jar
Installed: simplebundle (#10)
> start 10
SimpleBundle starting...
Hello World!
Started: simplebundle (#10)
> Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!

> stop 10
SimpleBundle stopping...
Stopped: simplebundle (#10)
> shutdown
> 
root@gumstix-custom-verdex:/media/card/knopflerfish_osgi_2.1.0/knopflerfish.org/osgi$
```

## Build Errors that Occurred 

### Basename: missing operand 

This error occurred repeatedly in the logs for gettext-native-0.14.1-r7 while running the command `bitbake gumstix-basic-image`.
Gettext is one of many GNU sources that is included in the OE repository snapshot and it's configured to build into the root filesystem image when `bitbake gumstix-basic-image` is executed.

All gettext compiler output is directed to a log file (log.do_compile.###) instead of to the console.  All log files are found here. (Filenames may differ on your machine due to the appended task/process numbers at the end of the filename.):

```
teresa@kaos ~ $ cd ~/gumstix/gumstix-oe_old/tmp/work/i686-linux/gettext-native-0.14.1-r7/temp
teresa@kaos ~/gumstix/gumstix-oe/tmp/work/i686-linux/gettext-native-0.14.1-r7/temp $ ls -al log.*
-rw-rw-r-- 1 teresa teresa 407198 Jul 11 23:50 log.do_compile.17273
-rw-rw-r-- 1 teresa teresa  52290 Jul 11 23:46 log.do_configure.14835
-rw-rw-r-- 1 teresa teresa      0 Jul 11 23:50 log.do_install.5179
-rw-rw-r-- 1 teresa teresa 221414 Jul 11 23:50 log.do_stage.5182
```

The basename errors were found in log.do_compile.#### file.

The problem stemmed from a previously installed JDK that was partially upgraded and therefore exhibited inconsistent behavior.

The fix was to `emerge virtual/jdk`.  By doing so the latest JDK was installed.  On Gentoo, multiple JDK's can be installed simultaneously, but one can be chosen as the active one by executing `java-config`:

```
teresa@kaos ~ $ java-config --list-available-vms     
The following VMs are available for generation-2:
1)      Blackdown JDK 1.4.2.03 [blackdown-jdk-1.4.2]
*)      Sun JDK 1.6.0.06 [sun-jdk-1.6]
```

On my system Sun JDK 1.6 is the active VM.

### Perl: undefined symbol: PL_op_mutex 

Another problem occurred during the compilation of the OE package libxml-parser-perl-native-2.34 into the rootfs image.
Below is an example snapshot of the error:

```
NOTE: Running task 380 of 1391 (ID: 1343, /home/teresa/gumstix/gumstix-oe/org.openembedded.snapshot/packages/perl/libxml-parser-perl-native_2.34.bb, do_configure)
NOTE: package libxml-parser-perl-native-2.34: started
NOTE: package libxml-parser-perl-native-2.34-r10: task do_configure: started
ERROR: function do_configure failed
ERROR: log data follows (/home/teresa/gumstix/gumstix-oe/tmp/work/i686-linux/libxml-parser-perl-native-2.34-r10/temp/log.do_configure.26090)
| perl: symbol lookup error: perl: undefined symbol: PL_op_mutex
| yes: standard output: Broken pipe
| yes: write error
NOTE: Task failed: /home/teresa/gumstix/gumstix-oe/tmp/work/i686-linux/libxml-parser-perl-native-2.34-r10/temp/log.do_configure.26090
NOTE: package libxml-parser-perl-native-2.34-r10: task do_configure: failed
ERROR: TaskFailed event exception, aborting
NOTE: package libxml-parser-perl-native-2.34: failed
ERROR: Build of /home/teresa/gumstix/gumstix-oe/org.openembedded.snapshot/packages/perl/libxml-parser-perl-native_2.34.bb do_configure failed
ERROR: Task 1343 (/home/teresa/gumstix/gumstix-oe/org.openembedded.snapshot/packages/perl/libxml-parser-perl-native_2.34.bb, do_configure) failed
NOTE: Tasks Summary: Attempted 379 tasks of which 136 didn't need to be rerun and 1 failed.
ERROR: '/home/teresa/gumstix/gumstix-oe/org.openembedded.snapshot/packages/perl/libxml-parser-perl-native_2.34.bb' failed
```

Although Perl was already installed on my build system, the default installation didn't support threads.  This was shown by the "perl: undefined symbol: PL_op_mutex" message.  You can check for thread support by executing `perl -V` and checking the values of the variables: usethreads and useithreads.  If they're both set to "undef" then thread support is turned off

To fix this, Perl must be recompiled with thread support on.  To do this, edit /etc/make.conf and add the line:

```
USE=" ithreads"
```

Then, re-emerge Perl and libperl.

```
kaos ~ # emerge perl
kaos ~ # emerge libperl
```

After perl is recompiled, check the new Perl binary for the existence of PL_op_mutex symbol.

```
teresa@kaos ~ $ strings /usr/bin/perl | grep PL_op_mutex
PL_op_mutex
```

And continue with OE basic image build.

```
teresa@kaos ~/gumstix/gumstix-oe $ bitbake -c clean gumstix-basic-image
teresa@kaos ~/gumstix/gumstix-oe $ bitbake gumstix-basic-image
```

### Javac: invalid flag: -1.5 

This error occurred while compiling the Classpath OE package.  Below is the error snapshot:

```
NOTE: package classpath-0.96.1-r2: task do_compile: started
ERROR: function do_compile failed
ERROR: log data follows (/home/teresa/gumstix/gumstix-oe/tmp/work/armv5te-angstrom-linux-gnueabi/classpath-0.96.1-r2/temp/log.do_compile.15352)
| NOTE: make
| Making all in lib
| make[1]: Entering directory `/home/teresa/gumstix/gumstix-oe/tmp/work/armv5te-angstrom-linux-gnueabi/classpath-0.96.1-r2/classpath-0.96.1/lib'
| true
| top_builddir=.. top_srcdir=.. /bin/sh ./gen-classlist.sh standard
| Adding java source files from srcdir '..'.
| Adding java source files from VM directory ../vm/reference
| /usr/bin/javac -1.5 -warn:-deprecation,serial,typeHiding,unchecked,unused,varargsCast -proceedOnError -bootclasspath '' -classpath ../vm/reference:..:../external/w3c_dom:../external/sax:../external/relaxngDatatype:../external/jsr166:.:: -d . @classes
| javac: invalid flag: -1.5
| Usage: javac <options> <source files>
| use -help for a list of possible options
| make[1]: *** [compile-classes] Error 2
| make[1]: Leaving directory `/home/teresa/gumstix/gumstix-oe/tmp/work/armv5te-angstrom-linux-gnueabi/classpath-0.96.1-r2/classpath-0.96.1/lib'
| make: *** [all-recursive] Error 1
| FATAL: oe_runmake failed
```

The problem stemmed from the Sun JDK 1.6 javac being used to compile Classpath. The javac -1.5 option only exists for Eclipse ecj compiler.  

The next step was to `emerge eclipse-ecj` because it didn't exist on my build system.

Once ecj was installed, the classpath.inc file in ~/gumstix/gumstix-oe/com.gumstix.collection/packages/classpath was edited so that the "with-ecj" option was set to ecj instead of Sun's javac:

```
-with-ecj=ecj-3.3
```

Next, the building of the Classpath package continued.

```
teresa@kaos ~/gumstix/gumstix-oe $ bitbake -c clean classpath
teresa@kaos ~/gumstix/gumstix-oe $ bitbake classpath
```

### Ecj Error: "java.lang.OutOfMemoryError: Java heap space" 

This error occurred during the compilation of the Classpath OE package.

Below is a snapshot of the error:

```
| NOTE: make
| Making all in lib
| make[1]: Entering directory `/home/teresa/gumstix/gumstix-oe/tmp/work/armv5te-angstrom-linux-gnueabi/classpath-0.96.1-r2/classpath-0.96.1/lib'
| mkdir -p ../gnu/java/locale
| ../scripts/generate-locale-list.sh > ../gnu/java/locale/LocaleData.java
| true
| top_builddir=.. top_srcdir=.. /bin/sh ./gen-classlist.sh standard
| Adding java source files from srcdir '..'.
| Adding java source files from VM directory ../vm/reference
| /usr/bin/ecj-3.3 -1.5 -warn:-deprecation,serial,typeHiding,unchecked,unused,varargsCast -proceedOnError -bootclasspath '' -classpath ../vm/reference:..:../external/w3c_dom:../external/sax:../external/relaxngDatatype:../external/jsr166:.:: -d . @classes
| Exception in thread "main" java.lang.OutOfMemoryError: Java heap space
|       at java.util.Arrays.copyOf(Arrays.java:2882)
|       at java.lang.AbstractStringBuilder.expandCapacity(AbstractStringBuilder.java:100)
|       at java.lang.AbstractStringBuilder.append(AbstractStringBuilder.java:390)
|       at java.lang.StringBuilder.append(StringBuilder.java:119)
|       at java.lang.Throwable.toString(Throwable.java:344)
|       at java.lang.String.valueOf(String.java:2827)
|       at java.io.PrintWriter.println(PrintWriter.java:710)
|       at java.lang.Throwable.printStackTrace(Throwable.java:509)
|       at org.eclipse.jdt.internal.compiler.Compiler.handleInternalException(Compiler.java:461)
|       at org.eclipse.jdt.internal.compiler.Compiler.compile(Compiler.java:411)
|       at org.eclipse.jdt.internal.compiler.batch.Main.performCompilation(Main.java:3410)
|       at org.eclipse.jdt.internal.compiler.batch.Main.compile(Main.java:1607)
|       at org.eclipse.jdt.internal.compiler.batch.Main.main(Main.java:1264)
| make[1]: *** [compile-classes] Error 1
```

The problem was that the Eclipse ecj compiler sends a VM option (i.e. java -Xmx512m) to increase the heap size to build Classpath.  This option can also be passed to the VM from the compiler using the -J flag. (i.e. javac -JXmx512m).  But the Eclipse ecj java compiler ignores -J and -X options.  Thus, the heap space is never enlarged and we have an error.

To fix this, edit the file /usr/share/java-config-2/launcher/launcher.bash and add the line 'gjl_java_args=" -Xmx512m"'.  This line must be right before the VM is executed.  

Below is part of the file with line added at the preferred location.

```
# Run it
# --------

# Rebuild arg list so it doesnt get messed up
for arg in "${@}"; do
    gjl_cmd_arg="${gjl_cmd_arg} \"${arg}\""
done

gjl_java_args=" -Xmx512m"

gjl_cmd="exec java ${gjl_args} ${gjl_java_args} ${gjl_starte} ${gjl_pkg_args} ${gjl_cmd_arg}"

if [[ -n ${gjl_pwd} ]]; then
    cd ${gjl_pwd}
fi

if [[ -n ${GJL_DEBUG} ]]; then
    echo "Using: ${GENTOO_VM}" >&2
    echo "Running: ${gjl_cmd}" >&2
fi

eval ${gjl_cmd}
```

Once done, continue with the building of the Classpath package:

```
teresa@kaos ~/gumstix/gumstix-oe $ bitbake -c clean classpath
teresa@kaos ~/gumstix/gumstix-oe $ bitbake classpath
```