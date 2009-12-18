
# DSP OSGi Component 

A DSP component must have the following components:

 * The physical structure of a DSP OSGi component
 * The definition of the component's data in XML Schema and its Java representation in JAXB;
 * Additional Java classes that represents the business logic and controllers of the component;
 * A Java class that defines the DSP OSGi Component;
 * A Java class that defines the OSGi Activator;
 * A MANIFEST.MF file that describes the OSGi application;
 * A build.xml file that bundles all the previous artifacts into a Jar file.

# Physical components organization 

All these artifacts are "jarred" together, which represents the basic DSP OSGi component. The physical arrangement of the artifacts is defined as follows:

 bundle/build.xml: automation scripts
 bundle/src: directory for Java source
 bundle/META-INF/MANIFEST.MF: OSGi manifest for the bundle
 bundle/schema: directory for the Xml Schema (not present in 0.1 version). 

An example of the file structure is defined at http://code.google.com/p/netbeams/source/browse/#svn/trunk/versions/v2/apps/osgi-bundles/dsp/DSPJSwingMouseClient. This example is a client for the Swing application that captures mouse actions.

In the current release DSP 0.1, the schema for the MouseActions example is defined at http://code.google.com/p/netbeams/source/browse/#svn/trunk/versions/v2/apps/xml/schemas/mouseaction.xsd

# Defining the DSP XML Schema 

The DSP component data must be defined as an XML Schema. This schema defines the basic data payload when the component "transfers data across the wire", through the process of schema transformation. As a consequence of such process, a set of Java classes are generated from the XML Schema complex types defined, and therefore, the DSP developer will be able to serialize the instances of the Java classes in XML instances, and vice-versa. For more information about it, please refer to the JAXB documentation at http://java.sun.com/webservices/docs/2.0/tutorial/doc/JAXBUsing2.html 

The only basic important step in defining the data schema is the root element must extend from the DSP XML complex type "*AbstractMessageContent*". Below is an example of an application XML Schema:

```
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:mouseaction="http://dsp.netbeams.org/demo/mouseaction.xsd"
    xmlns:dspmessage="http://www.netbeams.dsp.org/message.xsd" xmlns:jaxb="http://java.sun.com/xml/ns/jaxb"
    targetNamespace="http://dsp.netbeams.org/demo/mouseaction.xsd">

    <xs:import schemaLocation="message-content.xsd" namespace="http://www.netbeams.dsp.org/message.xsd" />
    
    <xs:simpleType name="buttonName">
        <xs:restriction base="xs:string">
 	    <xs:enumeration value="RIGHT"/>
 	    <xs:enumeration value="LEFT"/>
 	    <xs:enumeration value="CENTER"/>
            <xs:enumeration value="NONE"/>
	</xs:restriction>
    </xs:simpleType>
	
    <xs:simpleType name="eventName">
	<xs:restriction base="xs:string">
	     <xs:enumeration value="CLICKED"/>
	     <xs:enumeration value="RELEASED"/>
	     <xs:enumeration value="DRAGGED"/>
	     <xs:enumeration value="ENTERED"/>			
	     <xs:enumeration value="EXITED"/>
	     <xs:enumeration value="MOVED"/>
	</xs:restriction>
    </xs:simpleType>
	
    <xs:complexType name="mouseAction">
        <xs:attribute name="x" type="xs:int" />
        <xs:attribute name="y" type="xs:int" />
        <xs:attribute name="button" type="mouseaction:buttonName"/>
        <xs:attribute name="event" type="mouseaction:eventName" />
    </xs:complexType>

    <xs:element name="mouseActionsContainer">
        <xs:complexType>
            <xs:complexContent>
                <xs:extension base="dspmessage:AbstractMessageContent">
                    <xs:sequence minOccurs="1" maxOccurs="unbounded">
                        <xs:element name="mouseAction" type="mouseaction:mouseAction" />
                    </xs:sequence>
                </xs:extension>
            </xs:complexContent>
        </xs:complexType>
    </xs:element>

</xs:schema>
```

Please, refer to the XML SChema tutorials online in order to define XML Schemas, such as http://www.w3schools.com/Schema/default.asp.

Note that you can see an XML Schema as a Java class. It definitely resembles just like as it is, but differences are such the Java class properties can be defined as an attribute or an element (this is the oldest discussion at the XML Schema definition users). See the following image:

http://netbeams.googlecode.com/svn-history/r190/trunk/versions/v2/apps/xml/jaxb/mouseactions/mouseactions-xmlschema-diagram.jpg

Since our DSP component data is defined to be transferred over the Internet, we suggest the usage of attributes for Metadata as much as possible, and use elements in other cases, such as collection holders, etc.

## Generating the Java POJO classes from the XML Schema 

This XML instance was not created by hand. Instead, the creation was done by using the POJO (Plain-Old Java Objects) automatically generated from an ANT XML automated script. The following code snippet is the ANT automation script used to generate the classes represented by the XML Schema defined above. Please, consult the Apache ANT tutorial on how to run the main default ANT task "create-jar".

```
<?xml version="1.0"?>
<project name="mouseactions" default="create-jar">
    
    <import file="../jaxb.setup.xml"/>
	
    <property name="mouseactions-package" value="org.netbeams.dsp.demo.mouseactions" />
    <property name="java-src-dir" value="./java-src" />
    
    <target name="xjc-compile">
        <antcall target="jaxbsetup.xjc-compile">
            <param name="java-src" value="${java-src-dir}"/>
            <param name="schema.name" value="mouseaction.xsd" />
            <param name="package" value="${mouseactions-package}" />
        </antcall>
    </target>

    <target name="java-compile" depends="xjc-compile">
        <delete dir="./classes" />
        <mkdir dir="./classes" />
        <javac srcdir="./java-src" destdir="./classes" classpathref="jaxb.classpath" source="1.5" target="1.5" />
    </target>

    <target name="create-jar" depends="java-compile">
        <mkdir dir="./dist" />
        <jar destfile="./dist/mouseactions.jar" basedir="./classes" />
    </target>

    <target name="dist" depends="create-jar">
        <copy file="./dist/mouseactions.jar" todir="./../message/lib" />
    </target>

</project>
```

As a result of the use of this ANT script, Java source code is generated and compiled. The final package is a jar file called "mouseactions.jar". The POJO classes are located inside of this jar, and ready to be used in a Classpath of your Java client.

```
Note that this jar package containing the data for the component must be included
into the MANIFEST classpath for the deployment time.
```

The POJOS have been created are regular Java classes that you can instantiate by themselves and can use their set/get methods as usual. In this case, take a look at the following example of the usage of the generated classes:

```
MouseActionsContainer macontainer = new MouseActionsContainer();

MouseAction ma = new MouseAction();
ma.setButton(ButtonName.CENTER);
ma.setEvent(EventName.CLICKED);
ma.setX(3);
ma.setY(5);

MouseAction ma1 = new MouseAction();
ma1.setButton(ButtonName.NONE);
ma1.setEvent(EventName.MOVED);
ma1.setX(4);
ma1.setY(7);

macontainer.getMouseAction().add(ma);
macontainer.getMouseAction().add(ma1);
```

## Using the POJOS, Marshalling and Unmarshalling in XML 

As you can see in this code snippet, the container POJO is instanciated, and each of the MouseAction values. Following the XML Schema types, whenever the use of the JAXB framework is called, the marshalling process is to transform the Java Object instance in memory into XML (same as serialize). An instance of the XML schema above can be seen as follows:

```
<ns2:mouseActionsContainer xmlns:ns2="http://dsp.netbeams.org/demo/mouseaction.xsd">
      <mouseAction button="CENTER" event="CLICKED" x="3" y="5" />
      <mouseAction button="NONE" event="MOVED" x="4" y="7" />
</ns2:mouseActionsContainer>
``` 

The DSP Platform is responsible for doing the transformation whenever needed. For this reason, you don't need to do anything else, other than populate your POJOs with the correct data values.

# Additional Business classes 

In case your application needs more data process, feel free to create additional Java source code inside the source directory. The following directory contains additional classes and interfaces defined for the example http://code.google.com/p/netbeams/source/browse/#svn/trunk/versions/v2/apps/osgi-bundles/dsp/DSPJSwingMouseClient/src/org/netbeams/dsp/demo/mouseactions/controller

These additional classes may also include client API code for any other third-party Java API. The structure of packages can be arranged in any Java package organization, such as MVC, or any defined by the DSP component developer.

```
PLEASE NOTE THAT SINCE THE OSGi FRAMEWORK USED ONLY SUPPORTS JAVA 1.5, ONLY WRITE CODE TO THAT VERSION. 

BY USING AN IDE, PLEASE AVOID USING THE ANNOTATION @Overwrite SINCE IT CAUSES AN INCOMPATIBILITY PROBLEM.
```

# The DSP OSGi component 

The DSP OSGi component is defined through the implementation of the following Java Interface located at http://code.google.com/p/netbeams/source/browse/trunk/versions/v2/apps/osgi-bundles/dsp/DSPFramework/src/org/netbeams/dsp/DSPComponent.java

Special attention must be paid at the methods "start() and stop()".  

An example of such DSP component can be seen as follows:

```
package org.netbeams.dsp.demo.mouseactions.model.dsp;

import java.awt.event.WindowAdapter;
import java.awt.event.WindowEvent;
import java.util.ArrayList;
import java.util.Collection;
import java.util.concurrent.ExecutorService;

import org.netbeams.dsp.ComponentDescriptor;
import org.netbeams.dsp.DSPComponent;
import org.netbeams.dsp.DSPContext;
import org.netbeams.dsp.DSPException;
import org.netbeams.dsp.MessageCategory;
import org.netbeams.dsp.demo.mouseactions.controller.DSPMouseActionsProducer;
import org.netbeams.dsp.demo.mouseactions.controller.NetBeamsMouseCollector;
import org.netbeams.dsp.demo.mouseactions.view.NetBeamsMouseActionDemo;
import org.netbeams.dsp.demo.stocks.producer.StockProducer;
import org.netbeams.dsp.message.Message;
import org.netbeams.dsp.util.Log;

/**
 * MouseActionDSPComponent is the DSP component for the mouse actions. It starts a new JFrame
 * where the user can interact with the area, and consequently data will be generated and saved into a local
 * memory with a certain number.
 *
 * In order to acquire the data generated, the client to this API must register different MouseActionListeners
 * to the data producer, in this case, the JFrame instance. For demo purposes, this producer adds 3 different
 * listeners, including one for the DSP component and others.
 *
 * @author marcello de sales <marcello.sales@gmail.com>
 *
 */
public class MouseActionDSPComponent implements DSPComponent  {
    /**
     * Part of the DSP component
     */
    private static final ComponentDescriptor componentDescriptor;
    /**
     * Component type defined for the DSP framework to identify this message
     */
    public final static String COMPONENT_TYPE = "org.netbeams.dsp.example.miceaction";
    /**
     * Defines the type of payload that will be sent. Please refer to the XML packages with the defined value
     */
    public final static String MSG_CONTENT_TYPE_STOCK_TICK = "mouse.action";
   
    static {
        componentDescriptor = new ComponentDescriptor();
       
        Collection<MessageCategory> producedMessageCategories = new ArrayList<MessageCategory>();
        Collection<MessageCategory> consumedMessageCategories = new ArrayList<MessageCategory>();
        // MouseAction
        MessageCategory messageCategory 
            new MessageCategory(StockProducer.class.getName(), MSG_CONTENT_TYPE_STOCK_TICK);
       
        producedMessageCategories.add(messageCategory);
        componentDescriptor.setMsgCategoryProduced(producedMessageCategories);
        componentDescriptor.setMsgCategoryConsumed(consumedMessageCategories);
    }
    /**
     * This is the default DSP context defined by the OSGi framework.
     */
    private DSPContext context;
    /**
     * Defines the runtime component node ID where the instance will be running
     */
    private String componentNodeId;
    /**
     * Instance of the DSP Mouse Memo, a JFrame implementation of a mouse observer. It's used to capture the
     * mouse interactions with an area on the screen. The data generated from this component is then sent to
     * the DSP component via the DSPWorker executor
     */
    private NetBeamsMouseActionDemo demo;
    /**
     * The JFrameExecutor is responsible for executing the JFrame in different classloaders, and for the OSGi
     * context, it helps creating a new Swing thread.
     */
    private NetBeamsMouseActionDemo.JFrameExecutor jfexec;
    /**
     * The ExecutorService instance is responsible for starting and stopping the execution of the data collection.
     * NOTE that this is a strongly-coupled reference to the ExecutorService from
     * DSPMouseActionsHttpServerCollectorClient.scheduler, which is just an instance of
     * Executors.newSingleThreadScheduledExecutor()
     */
    private ExecutorService dspDataSend;

    //@Override
    public String getComponentType() {
        return COMPONENT_TYPE;
    }

    //@Override
    public ComponentDescriptor getComponentDescriptor() {
        return componentDescriptor;
    }

    //@Override
    public void initComponent(String componentNodeId, DSPContext context) throws DSPException {
        Log.log(COMPONENT_TYPE + ".initComponent()");

        this.context = context;
        this.componentNodeId = componentNodeId;
    }

    //@Override
    public String getComponentNodeId() {
        return componentNodeId;
    }

    //@Override
    public void deliver(Message request) throws DSPException {
        // TODO How we should handle an invokation to this method when the
        // component is not a consumer?
    }

    //@Override
    public Message deliverWithReply(Message message) throws DSPException {
        // TODO How we should handle an invokation to this method when the
        // component is not a consumer?
        return null;
    }

    //@Override
    public Message deliverWithReply(Message message, long waitTime) throws DSPException {
        // TODO Auto-generated method stub
        return null;
    }

    //@Override
    public void startComponent() {
        Log.log("MouseAction.startComponent()");
       
        this.demo = new NetBeamsMouseActionDemo();
        this.jfexec = new NetBeamsMouseActionDemo.JFrameExecutor(this.demo);
       
        javax.swing.SwingUtilities.invokeLater(this.jfexec);
        this.jfexec.addWindowListener(new WindowAdapter () {
            public void windowClosing(WindowEvent e) {
                  try {
                      System.out.println("Closing the mouse demo window... Stopping the component");
                     
                      stopComponent();
                     
                } catch (Exception e1) {
                    e1.printStackTrace();
                }
              }
        });
       
        NetBeamsMouseCollector mc = NetBeamsMouseCollector.makeNewNetBeamsMouseCollector();
        demo.addNetBeamsMouseListener(mc);
       
//      NetBeamsMouseSystemOutput systemOutObserver = new NetBeamsMouseSystemOutput();
//      demo.addNetBeamsMouseListener(systemOutObserver);
       
        DSPMouseActionsProducer hs = new DSPMouseActionsProducer(context, this);
        demo.addNetBeamsMouseListener(hs);
        this.dspDataSend = DSPMouseActionsProducer.scheduler;
    }

    //@Override
    public void stopComponent() {
        Log.log("MouseAction.stopComponent()");
        this.dspDataSend.shutdown();
    }
}
```

Other specific steps are the transformation of the specific component data into a DSP Message instance. The example is defined at http://code.google.com/p/netbeams/source/browse/trunk/versions/v2/apps/osgi-bundles/dsp/DSPJSwingMouseClient/src/org/netbeams/dsp/demo/mouseactions/controller/DSPMouseActionsProducer.java

Note that the MouseActionsContainer is the Java representation of the MouseActionsContainer XML Schema. Before the send method is called, a call to the method "makeMouseActionsContainerFromMouseActions()" creates a new instance of that Java class, populates it with the internal data instances, and passes it to the method send(), which is responsible to send the data to the DSP Broker.

```
        /**
         * @return the MouseActionsContainer for the given set of mouseActions, which is passed
         * in the instantiation of an instance of this DSPMouseWorker.
         */
        private MouseActionsContainer makeMouseActionsContainerFromMouseActions() {
            MouseActionsContainer actionsContainer = new MouseActionsContainer();
            for (NetBeamsMouseInfo mouseInfoCollected : this.mouseActions) {
                MouseAction mc = new MouseAction();
                mc.setButton(ButtonName.fromValue(mouseInfoCollected.getMouseButton().toString()));
                mc.setEvent(EventName.fromValue(mouseInfoCollected.getMouseAction().toString()));
                mc.setX((int) mouseInfoCollected.getPointClicked().getX());
                mc.setY((int) mouseInfoCollected.getPointClicked().getY());

                actionsContainer.getMouseAction().add(mc);
            }
        }          

        /**
         * The DSP interface where the message is sent through the Broker. 
         * @param data is the payload for the DSP component. It contains the given MouseActionsContainer with
         * the measurements of the mouse captured from the JFrame.
         * @throws DSPException with any communication error in the platform.
         */
        private void send(MouseActionsContainer data) throws DSPException {
            // Create the message
            Message message = MessageFactory.newMessage(MeasureMessage.class, data, baseComponent);
            Log.log("MouseAction.prepareDSPData()");

            if (data == null) {
                Log.log("MouseActionData is null");
            } else {
                if (data.getMouseAction() == null) {
                    Log.log("MouseAction Collection is null");
                } else {
                    Log.log("Mouse Collection size is " + data.getMouseAction().size());
                }
            }

            // Always check if there is a broker available
            MessageBrokerAccessor messageBroker = bc.getDataBroker();
            if (messageBroker != null) {
                messageBroker.send(message);
            } else {
                Log.log("MouseAction.push: Message Broker not available");
            }
        }
```

# DSP OSGi Activator 

OSGi Activators are responsible to glue the business logic and DSP component classes to the OSGi environment. In this case, a DSP component needs to define its own Activator to start and stop a given component. An example of an Activator is defined at http://code.google.com/p/netbeams/source/browse/trunk/versions/v2/apps/osgi-bundles/dsp/DSPJSwingMouseClient/src/org/netbeams/dsp/demo/mouseactions/osgi/MouseActionsActivator.java

```
package org.netbeams.dsp.demo.mouseactions.osgi;

import org.netbeams.dsp.demo.mouseactions.model.dsp.MouseActionDSPComponent;
import org.netbeams.dsp.platform.osgi.ActivatorHelper;
import org.netbeams.dsp.util.Log;
import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;
import org.osgi.framework.ServiceRegistration;

/**
 * OSGi Activator for the Mouse Actions
 * 
 * @author marcello de sales <marcello.sales@gmail.com>
 */
public class MouseActionsActivator implements BundleActivator{
	/**
	 * Regular OSGi BundleContext instance
	 */
	private BundleContext bundleContext;
	/**
	 * Service registration for the mouse application
	 */
	private ServiceRegistration serviceRegistration;
	/**
	 * The DSP component that produces Mouse Actions through a JFrame
	 */
	private MouseActionDSPComponent producer;
	
    //@Override
    public void start(BundleContext bc) throws Exception {
        Log.log("MouseActions.Activate.start()");
        this.bundleContext = bc;
        this.producer = new MouseActionDSPComponent();
        this.serviceRegistration = ActivatorHelper.registerOSGIService(bc, this.producer);
        
    }

    //@Override
    public void stop(BundleContext bc) throws Exception {
        Log.log("MouseActions.Activator.stop()");
        ActivatorHelper.unregisterOSGIService(this.bundleContext, this.serviceRegistration);
        producer.stopComponent();
    }
}
```

The instances of the main DSP component and any necessary client that interfaces with the OSGi world must be instantiated at this moment. The implementation of the methods start() and stop() are necessary to start the DSP component stance and stop it. Furthermore, the steps followed by these actions are to register and unregister the services on each of the respective method calls.

If you need more information about OSGi development such as tutorials and documentation, please go to http://felix.apache.org/site/apache-felix-osgi-tutorial.html or http://www.knopflerfish.org/tutorials/osgi_tutorial.pdf.

# DSP OSGi Component MANIFEST.MF =  

In order to bundle a complete DSP OSGi component, a MANIFEST.MF file must be created in order to specify what's inside of the Jar file, to be explained in the next section. The basic way to describe what a Jar file is, please go to http://java.sun.com/developer/Books/javaprogramming/JAR/basics/manifest.html for more details.

An OSGi bundle MANIFEST.MF file includes more variables that are particular to the OSGi framework. An example of a given OSGi manifest artifact is define at http://code.google.com/p/netbeams/source/browse/trunk/versions/v2/apps/osgi-bundles/dsp/DSPJSwingMouseClient/META-INF/MANIFEST.MF

```
Manifest-Version: 1.0
Bundle-Activator: org.netbeams.dsp.demo.mouseactions.osgi.MouseActionsActivator
Bundle-Category: DSP DEMO
Bundle-ClassPath: ., libs/commons-httpclient-3.1.jar, libs/commons-codec-1.3.jar, libs/commons-logging-1.1.1.jar, libs/mouseactions.jar
Bundle-Description: DSP Mouse Actions Producer on Desktop - JFrame 
Bundle-ManifestVersion: 2
Bundle-Name: Mouse Action
Bundle-SymbolicName: DSPMouseActionsDemo
Bundle-Vendor: NetBEAMS.org
Bundle-Version: 0.1
Import-Package: org.netbeams.dsp, org.netbeams.dsp.message, org.netbeams.dsp.util, org.netbeams.dsp.platform.osgi, org.osgi.framework, org.netbeams.dsp.messagesdirectory.controller, org.apache.log4j 
```

Most of the variables defined in this manifest file are defined for the OSGi environment. The most important in this file are:

 * Bundle-Activator: defines the complete name of the Activator Java class. It must include the entire Java class name, which includes the specification of the package. Therefore, the Java class org.netbeams.dsp.demo.mouseactions.osgi.MouseActionsActivator is the OSGi activator;

 * Bundle-ClassPath: defines the list of third-party Java APIs that are used by the bundle. In this case, the path specified are related to the Jar file itself, since these jars are included inside. The 3 "commons" jars are included to the DSP component only, not to the OSGi environment as needed jar files for the component. Finally, the jar for the data representation is the mouseactions.jar, as it was generated before (explained on section "Generating the Java POJO classes from the XML Schema";

 * Import-Package: specifies the Java packages that MUST be imported to the DSP component. These packages MUST be available by the OSGi environment as the form of Export-Package (not included in this MANIFEST.MF. So, the org.osgi.framework is the only package used.
 
Another example that uses all of the OSGi variables in the MANIFEST.MF resource is the one defined for the DSP Platform at http://code.google.com/p/netbeams/source/browse/trunk/versions/v2/apps/osgi-bundles/dsp/DSPPlatform/META-INF/MANIFEST.MF

```
Manifest-Version: 1.0
Bundle-Activator: org.netbeams.dsp.platform.Activator
Bundle-Category: DSP
Bundle-ClassPath: ., libs/jdom.jar, libs/xerces.jar, libs/xml-apis.jar, libs/log4j-1.2.15.jar, libs/pax-web-service-0.5.1.jar, libs/http_all-2.1.0.jar
Bundle-Description: DSP Platform implementation
Bundle-ManifestVersion: 2
Bundle-Name: DSP Platform
Bundle-SymbolicName: DSPPlatform
Bundle-Vendor: NetBEAMS.org
Bundle-Version: 0.1
Export-Package: org.netbeams.dsp.platform.osgi, org.apache.log4j, org.osgi.service.http, javax.servlet, javax.servlet.http
Import-Package: org.netbeams.dsp, org.netbeams.dsp.message, org.netbeams.dsp.util, org.osgi.framework
```

The Export-Package variable can define 2 types of Java packages: 
 * Packages defined from the any custom Java code defined by the bundle;
 * Packages defined by any Java API defined by the Bundle-ClassPath list.

# The build.xml automation script to create the jar 

The bundle is created using Apache ANT scripts. For more information, please refer to the Apache ANT documentation: http://ant.apache.org/manual/index.html

The following script must be defined to create the Jar for the application. Note that any additional Jars must be specified. The script automation for the example is defined at http://code.google.com/p/netbeams/source/browse/trunk/versions/v2/apps/osgi-bundles/dsp/DSPJSwingMouseClient/build.xml. By means of tasks, the automation script define OS operations to move files, make calls, etc...

```
<?xml version="1.0"?>
<project name="dsp-mouse-producer-jswing" default="dsp-mouse-producer-jswing.all">
    
    <import file="../../../../init-targets.xml"/>
        
    <target name="dsp-mouse-producer-jswing.all" depends="init, dsp-mouse-producer-jswing.compile, dsp-mouse-producer-jswing.jar"/>
    
    <target name="dsp-mouse-producer-jswing.init">
        <property name="THIS.DEMO.BUNDLE.NAME" value="DSPJSwingMouseClient" />
        <property name="THIS.DEMO.BASE.DIR" value="${DSP.BUNDLES}/${THIS.DEMO.BUNDLE.NAME}"/>
        <property name="THIS.DEMO.RUNTIME.DIR" value="${DSP.RUNTIME}/demos/mouseview" />
    </target>
    
    <target name="dsp-mouse-producer-jswing.compile" depends="dsp-mouse-producer-jswing.init">
        
        <path id="dsp-mouse-producer.classpath">
            <pathelement location="${XML.JAXB}/message/dist/message.jar"/>
            <pathelement location="${XML.JAXB}/mouseactions/dist/mouseactions.jar"/>
            <path refid="project.class.path"/>
        </path>
            
        <mkdir dir="${THIS.DEMO.BASE.DIR}/classes" />
        <javac destdir="${THIS.DEMO.BASE.DIR}/classes" debug="on" srcdir="${THIS.DEMO.BASE.DIR}/src">
            <classpath refid="dsp-mouse-producer.classpath"/>
        </javac>
    </target>
    
    <target name="dsp-mouse-producer-jswing.jar" depends="dsp-mouse-producer-jswing.compile">
        <mkdir dir="${THIS.DEMO.RUNTIME.DIR}" />
        
        <mkdir dir="${THIS.DEMO.BASE.DIR}/tmp/"/>
        
        <mkdir dir="${THIS.DEMO.BASE.DIR}/classes/libs"/>
        <copy todir="${THIS.DEMO.BASE.DIR}/classes/libs">
            <fileset dir="${XML.JAXB}/mouseactions/dist" includes="*.jar"/>
        </copy>
    
        
         <copy todir="${THIS.DEMO.BASE.DIR}/tmp/">
             <fileset dir="${THIRDPARTY}/apache/" includes="commons-httpclient-3.1.jar"/>
         	<fileset dir="${THIRDPARTY}/apache/" includes="commons-logging-1.1.1.jar"/>
         	<fileset dir="${THIRDPARTY}/apache/" includes="commons-codec-1.3.jar"/>
         </copy>
         
         <jar basedir="${THIS.DEMO.BASE.DIR}/classes" 
             jarfile="${THIS.DEMO.RUNTIME.DIR}/deployment/${THIS.DEMO.BUNDLE.NAME}-${DSP.VERSION}.jar" 
             compress="true" includes="**/*" 
             manifest="${THIS.DEMO.BASE.DIR}/META-INF/MANIFEST.MF">
   
            <zipfileset dir="${THIS.DEMO.BASE.DIR}/tmp/" includes="*.jar" prefix="libs"/>
         </jar>
        <delete dir="${THIS.DEMO.BASE.DIR}/tmp/"/>
    </target>
    
    <target name="dsp-mouse-producer-jswing.clean" depends="dsp-mouse-producer-jswing.init">
        <delete dir="${THIS.DEMO.BASE.DIR}/classes" />
    </target>
    
</project>
```