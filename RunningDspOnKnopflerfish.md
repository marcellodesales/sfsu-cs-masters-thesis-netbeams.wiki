
# Pre-requirements 

 * The file *start-knopflerfish-for-dsp* exists under your knopflerfish directory;

After you have [InstallingDsp installed DSP], you can run Knopflerfish from its directory. If not, visit the installation page.

# Details 

Run knopflerfish using the script:

```
cd KNOPFLERFISH_HOME/osgi/
./start-knopflerfish-for-dsp
```

When knopflerfish opens, just install the following bundles, in the following sequence:

 # v2/runtime/DSPFramework-0.x.jar
 # v2/runtime/DSPPlatform-0.x.jar

Verify the version documentation for more information about how to start and stop the demos for the DSP. As for today, DSP 0.1 installs the demos inside the deployment directory automatically once you run the DSPPlatform bundle:

 * v2/runtime/deployment/DSPStockData-0.1.jar
 * v2/runtime/deployment/DSPStockConsumer-0.1.jar
 * v2/runtime/deployment/DSPStockProducer-0.1.jar
 
Here's a screenshot of the version of the complete integration of DSP on Eclipse, the final execution script to execute Knopflerfish with support to Log4J for debugging. It shows the source codes list for each bundle in the project, the Ant view with the build.xml list. In the center, the command-line executing the executable script for the integration of DSP on Knopflerfish. At this point, the script was used to open Knopflerfish, located in the bottom-right side of the screenshot.

[http://netbeams.googlecode.com/svn/wiki/dsp-0.1-eclipse-knopflerfish-integration.png]