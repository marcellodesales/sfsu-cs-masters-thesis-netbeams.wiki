
# Introduction 

First, follow the instructions on how to [http://code.google.com/p/netbeams/wiki/CreatingDSPBundles Create a DSP Bundle].

The test DSP bundle used in this example is DSPTestRandomNumGen. 

It generates a single random number every five seconds and appends it to a growing list of numbers and sends this list to a destination "consumer" bundle.


# DSP Bundle Testing 

Once you have written your DSP bundle, you will need to modify three configuration files :

    * trunk/versions/v2/config/matcher_config.xml
    * trunk/versions/v2/config/deployment/config.xml
    * trunk/versions/v2/build.xml


==I. Modifing Matcher_config.xml

Using the same example bundle, add a new {{{ <matchRule></matchRule> }}} XML
block to matcher_config.xml.  

The ruleid can be any string name.  "LOCAL" refers to the localhost address (i.e. 127.0.0.1).

This ruleset describes data being sent from the DSPTestRandomNumGen bundle to the
DSPWireTransportClient bundle.

```
        <matchRule>
		<ruleid>randomNum2Transportclientr</ruleid>
		<matchCriteria>
			<nodeAddress>LOCAL</nodeAddress>
			<componentType>org.netbeams.dsp.test.randomnumber</componentType>	
		</matchCriteria>
		<matchTarget>
			<nodeAddress>LOCAL</nodeAddress>
			<componentType>org.netbeams.dsp.wiretransport.client
			</componentType>
		</matchTarget>
	</matchRule>

```


==II. Modifying Config.xml

Using the same example bundle, add the following XML code block to config.xml:

```
    <component>
        <name>DSPTestRandomNumGen</name>
        <bundle>DSPTestRandomNumGen-0.1.jar</bundle>
        <priority>75</priority>
        <required />
    </component>
```

==III. Modifying Build.xml

The build.xml (DSP General Builder) file must be modified .

Add the following line to the list of import statements at the beginning of the file:

```
   <import file="apps/osgi-bundles/dsp/DSPTestRandomNumGen/build.xml" />
```

And add:

```
   dsp.rng.all
```

to the line:

```
   <target name="all" depends="setup, message.all, dsproperty.all, stocktick.all, dsp-framework.all, dsp-platform.all, dsp-wire-transport-client.all, dsp-wire-transport-server.all, dsp-management.all, dsp-stock-consumer.all, dsp-stock-producer.all, dsp-mouse-producer-jswing.all" />
```


==IV. Create Environment Variables=== 

If you have not already done so, set up the following environment variables:

  * export DSP_RUNTIME=$HOME/workspace/netBEAMS2_OSGi_General/runtime
  * export KNOPFLERFISH_HOME=$HOME/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi

Next, download the run script and execute your code.

==V. Download Run Script

Download the Bash run script, [http://code.google.com/p/netbeams/source/browse/trunk/versions/v2/thirdparty/knopflerfish/2.1.1/scripts/run-netbeams.sh run-netbeams.sh], from the code repository and place it in your $HOME directory.  

If you are running tcsh, make changes to the script accordingly.  `Chmod 755` the script. 


==VI. Execute Run Script
 
`Chmod 755` the script and run it:

```
teresa@elemental$ bash run-netbeams.sh
```

Below is expected output from a successful run.  

```
Knopflerfish OSGi framework, version 4.0.9
Copyright 2003-2008 Knopflerfish. All Rights Reserved.

See http://www.knopflerfish.org for more information.
Loading xargs file /usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/netbeams.xargs
Loading xargs file /usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/props.xargs
Removed existing fwdir /usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/fwdir
Installed: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/log/log_api-2.0.1.jar (id#1)
Installed: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/console/console_api-2.0.1.jar (id#2)
Installed and started: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/cm/cm_api-2.0.1.jar (id#3)
Installed and started: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/log/log-2.0.1.jar (id#4)
Installed and started: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/console/console-2.0.1.jar (id#5)
Installed and started: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/consoletty/consoletty-2.0.0.jar (id#6)
Installed and started: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/frameworkcommands/frameworkcommands-2.0.1.jar (id#7)
Installed and started: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/logcommands/logcommands-2.0.0.jar (id#8)
Installed and started: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/useradmin/useradmin_api-2.0.1.jar (id#9)
> Framework launched
Installed: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/netbeams/DSPFramework-0.1.jar (id#10)
Installed: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/netbeams/DSPPlatform-0.1.jar (id#11)
2009-02-14 16:01:30,989; INFO  [main] org.netbeams.dsp.platform.Activator: start() invoked.
2009-02-14 16:01:30,995; INFO  [main] org.netbeams.dsp.platform.Activator: DSP_HOME = /usr/home/teresa/workspace/netBEAMS2_OSGi_General/runtime
2009-02-14 16:01:31,053; INFO  [main] org.netbeams.dsp.platform.Platform: init()
2009-02-14 16:01:31,073; INFO  [main] org.netbeams.dsp.platform.matcher.Matcher: initComponent() invoked. Component node id: Marcher
2009-02-14 16:01:31,074; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: readConfiguration() invoked.
2009-02-14 16:01:31,076; INFO  [main] org.netbeams.dsp.platform.matcher.Matcher: Reading configuration file: /usr/home/teresa/workspace/netBEAMS2_OSGi_General/runtime/deployment/matcher_config.xml
2009-02-14 16:01:31,236; INFO  [main] org.netbeams.dsp.platform.management.component.BootstrapConfigurator: init() invoked. Boostrap directory: /usr/home/teresa/workspace/netBEAMS2_OSGi_General/runtime/bootstrap
2009-02-14 16:01:31,238; INFO  [main] org.netbeams.dsp.platform.management.component.BootstrapConfigurator: Add file DSPStockConsumer_001.xml to DSPStockConsumer
2009-02-14 16:01:31,239; INFO  [main] org.netbeams.dsp.platform.management.component.BootstrapConfigurator: Add file DSPWireTransportClient_001.xml to DSPWireTransportClient
2009-02-14 16:01:31,243; INFO  [main] org.netbeams.dsp.platform.Platform: init() completed
2009-02-14 16:01:31,245; INFO  [main] org.netbeams.dsp.platform.Platform: start()
2009-02-14 16:01:31,246; INFO  [main] org.netbeams.dsp.platform.broker.MessageBroker: start()
2009-02-14 16:01:31,247; INFO  [main] org.netbeams.dsp.platform.management.component.ComponentManager: start()
2009-02-14 16:01:31,248; INFO  [main] org.netbeams.dsp.platform.management.component.ComponentManager: startDSPBundleController()
2009-02-14 16:01:31,249; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: start()
2009-02-14 16:01:31,250; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Registering OSGi service listner()
2009-02-14 16:01:31,252; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: findPreregisteredDSPServices()
2009-02-14 16:01:31,253; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Install dsp components. Deployment directory: /usr/home/teresa/workspace/netBEAMS2_OSGi_General/runtime/deployment
2009-02-14 16:01:31,279; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Install bundles.
2009-02-14 16:01:31,281; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Read config for bundle name:DSPWireTransportClient
2009-02-14 16:01:31,284; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Installing bundle file name DSPWireTransportClient-0.1.jar
2009-02-14 16:01:31,344; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Read config for bundle name:DSPTestRandomNumGen
2009-02-14 16:01:31,345; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Installing bundle file name DSPTestRandomNumGen-0.1.jar
2009-02-14 16:01:31,379; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: start bundles
2009-02-14 16:01:31,380; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Starting DSPWireTransportClient
2009-02-14 16:01:31,386; INFO  [main] org.netbeams.dsp.wiretransport.client.osgi.DSPWireTransportClientActivator: WireTransportClient.Activate.start()
2009-02-14 16:01:31,415; INFO  [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Starting DSP Transport Client...
2009-02-14 16:01:31,419; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Registering dsp component: class org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient
2009-02-14 16:01:31,421; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Bundle mapped to component name DSPWireTransportClient
2009-02-14 16:01:31,424; INFO  [main] org.netbeams.dsp.platform.management.component.ComponentManager: attach component name  DSPWireTransportClient
2009-02-14 16:01:31,442; INFO  [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Initializing component: DSPWireTransportClient with context org.netbeams.dsp.platform.DSPContextImpl@1db05b2
2009-02-14 16:01:31,447; DEBUG [main] org.netbeams.dsp.platform.management.component.ComponentManager: notifyDirectoryService()
2009-02-14 16:01:31,448; INFO  [main] org.netbeams.dsp.platform.broker.MessageBroker: attach dsp component DSPWireTransportClient
2009-02-14 16:01:31,449; INFO  [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Starting component
2009-02-14 16:01:31,450; INFO  [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Scheduling the transport senders to wake up at every 60 seconds...
2009-02-14 16:01:31,473; INFO  [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient$DspTransportSender: Starting the DSP Wire Transport Client...
2009-02-14 16:01:31,513; INFO  [pool-1-thread-1] org.netbeams.dsp.wiretransport.client.model.MessagesQueues: Initializing the local Messages Queues
2009-02-14 16:01:31,517; DEBUG [pool-1-thread-1] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient$DspTransportSender: Retrieving all messages from the Messages Queue for transmission...
2009-02-14 16:01:31,518; DEBUG [pool-1-thread-1] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient$DspTransportSender: Messages Container size is 0.
2009-02-14 16:01:31,519; DEBUG [pool-1-thread-1] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient$DspTransportSender: No messages registered in the Messages Queue...
2009-02-14 16:01:31,520; DEBUG [pool-1-thread-1] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient$DspTransportSender: Stopping the Wire Transport for 60 seconds...
2009-02-14 16:01:31,525; INFO  [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Initializing client with hostname 'elemental' / IP address '192.168.0.199'
2009-02-14 16:01:31,526; INFO  [main] org.netbeams.dsp.platform.management.component.ComponentManager: Send bootstrap messages to DSPWireTransportClient
2009-02-14 16:01:31,527; DEBUG [main] org.netbeams.dsp.platform.management.component.BootstrapConfigurator: BootstrapConfigurator.createMessages(): DSPWireTransportClient
2009-02-14 16:01:31,528; INFO  [main] org.netbeams.dsp.platform.management.component.BootstrapConfigurator: Unmarshalling configuration file /usr/home/teresa/workspace/netBEAMS2_OSGi_General/runtime/bootstrap/DSPWireTransportClient_001.xml
2009-02-14 16:01:32,189; INFO  [main] org.netbeams.dsp.platform.management.component.BootstrapConfigurator: createMessages(): #1
2009-02-14 16:01:32,190; INFO  [main] org.netbeams.dsp.platform.broker.MessageBroker: send() message id : 632600ac-136e-41b0-9692-607fed480300
2009-02-14 16:01:32,193; DEBUG [main] org.netbeams.dsp.platform.broker.MessageBroker: message summary: id=632600ac-136e-41b0-9692-607fed480300; producer=org.netbeams.dsp.platform.management.component.ComponentManager; content type=org.netbeams.dsp.data.property; consumer=org.netbeams.dsp.wiretransport.client,
2009-02-14 16:01:32,194; DEBUG [main] org.netbeams.dsp.platform.broker.MessageBroker: Message has pre-defined consumer
2009-02-14 16:01:32,195; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: match() invoked for message632600ac-136e-41b0-9692-607fed480300
2009-02-14 16:01:32,196; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: try match for ruleproducer_consumer_local_01
2009-02-14 16:01:32,201; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: no match for type
2009-02-14 16:01:32,202; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: try match for ruleproducer_consumer_local_02
2009-02-14 16:01:32,203; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: no match for type
2009-02-14 16:01:32,204; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: try match for rulemouse2weblogger
2009-02-14 16:01:32,205; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: **MATCH**
2009-02-14 16:01:32,206; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: try match for rulemouseActionsToMessagesQueue
2009-02-14 16:01:32,207; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: no match for type
2009-02-14 16:01:32,208; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: try match for ruleproducer_consumer_local_01
2009-02-14 16:01:32,209; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: no match for type
2009-02-14 16:01:32,209; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: try match for rulerandomNum2WebLogger
2009-02-14 16:01:32,210; DEBUG [main] org.netbeams.dsp.platform.matcher.Matcher: no match for type
2009-02-14 16:01:32,212; DEBUG [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Deliverying DSP message to this component
2009-02-14 16:01:32,214; DEBUG [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Update messages delivered: configuring DSP Wire Transport Server with Properties
2009-02-14 16:01:32,292; DEBUG [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Update Property: WIRE_TRANSPORT_SERVER_IP=127.0.0.1
2009-02-14 16:01:32,293; DEBUG [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Update Property: WIRE_TRANSPORT_SERVER_PORT=8080
2009-02-14 16:01:32,294; DEBUG [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Update Property: HTTP_SERVER_BASE_URI=/transportDspMessages
2009-02-14 16:01:32,295; DEBUG [main] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Update Property: HTTP_SERVER_REQUEST_VARIABLE=dspMessagesContainer
2009-02-14 16:01:32,296; WARN  [main] org.netbeams.dsp.platform.broker.MessageBroker: No attached dsp component id=null;node=LOCAL;type=org.netbeams.dsp.platform.channel;
2009-02-14 16:01:32,300; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Starting DSPTestRandomNumGen
2009-02-14 16:01:32,319; INFO  [main] org.netbeams.dsp.test.randomnumber.RandomNumberActivator: Starting...
2009-02-14 16:01:32,334; DEBUG [main] org.netbeams.dsp.test.randomnumber.RandomNumberDSPComponent: Instantiating the RandomNumber DSP component
2009-02-14 16:01:32,337; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Registering dsp component: class org.netbeams.dsp.test.randomnumber.RandomNumberDSPComponent
2009-02-14 16:01:32,338; INFO  [main] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Bundle mapped to component name DSPTestRandomNumGen
2009-02-14 16:01:32,339; INFO  [main] org.netbeams.dsp.platform.management.component.ComponentManager: attach component name  DSPTestRandomNumGen
2009-02-14 16:01:32,340; INFO  [main] org.netbeams.dsp.test.randomnumber.RandomNumberDSPComponent: Initializing component: DSPTestRandomNumGen
2009-02-14 16:01:32,341; DEBUG [main] org.netbeams.dsp.platform.management.component.ComponentManager: notifyDirectoryService()
2009-02-14 16:01:32,342; INFO  [main] org.netbeams.dsp.platform.broker.MessageBroker: attach dsp component DSPTestRandomNumGen
2009-02-14 16:01:32,342; INFO  [main] org.netbeams.dsp.test.randomnumber.RandomNumberDSPComponent: Starting Random Number DSP component
2009-02-14 16:01:32,383; INFO  [main] org.netbeams.dsp.platform.management.component.ComponentManager: Send bootstrap messages to DSPTestRandomNumGen
2009-02-14 16:01:32,384; DEBUG [main] org.netbeams.dsp.platform.management.component.BootstrapConfigurator: BootstrapConfigurator.createMessages(): DSPTestRandomNumGen
2009-02-14 16:01:32,385; INFO  [main] org.netbeams.dsp.platform.management.component.BootstrapConfigurator: createMessages(): #0
2009-02-14 16:01:32,387; INFO  [main] org.netbeams.dsp.platform.Platform: start() completed
2009-02-14 16:01:32,389; INFO  [main] org.netbeams.dsp.platform.Activator: start() completed.
Installed and started: file:/usr/home/teresa/knopflerfish_osgi_2.1.1/knopflerfish.org/osgi/jars/netbeams/DSPPlatform-0.1.jar (id#11)
2009-02-14 16:01:32,413; DEBUG [Thread-2] org.netbeams.dsp.test.randomnumber.RandomNumberProducer: Random Numbers to be sent from 192.168.0.199
2009-02-14 16:01:32,415; DEBUG [Thread-2] org.netbeams.dsp.test.randomnumber.RandomNumberProducer: Total number of Randum Numbers: 1
2009-02-14 16:01:32,420; DEBUG [Thread-2] org.netbeams.dsp.test.randomnumber.RandomNumberProducer: Random Numbers to be sent to 127.0.0.1
2009-02-14 16:01:32,506; INFO  [Thread-2] org.netbeams.dsp.platform.broker.MessageBroker: send() message id : 670f365c-a419-4435-b392-4323cc4fc8db
2009-02-14 16:01:32,507; DEBUG [Thread-2] org.netbeams.dsp.platform.broker.MessageBroker: message summary: id=670f365c-a419-4435-b392-4323cc4fc8db; producer=org.netbeams.dsp.test.randomnumber; content type=org.netbeams.dsp.data.property; consumer=org.netbeams.dsp.wiretransport.client,
2009-02-14 16:01:32,509; DEBUG [Thread-2] org.netbeams.dsp.platform.broker.MessageBroker: Message has pre-defined consumer
2009-02-14 16:01:32,509; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: match() invoked for message670f365c-a419-4435-b392-4323cc4fc8db
2009-02-14 16:01:32,510; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: try match for ruleproducer_consumer_local_01
2009-02-14 16:01:32,511; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: no match for node.
2009-02-14 16:01:32,512; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: try match for ruleproducer_consumer_local_02
2009-02-14 16:01:32,513; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: no match for node.
2009-02-14 16:01:32,513; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: try match for rulemouse2weblogger
2009-02-14 16:01:32,514; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: no match for node.
2009-02-14 16:01:32,515; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: try match for rulemouseActionsToMessagesQueue
2009-02-14 16:01:32,516; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: no match for node.
2009-02-14 16:01:32,517; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: try match for ruleproducer_consumer_local_01
2009-02-14 16:01:32,518; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: no match for node.
2009-02-14 16:01:32,518; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: try match for rulerandomNum2WebLogger
2009-02-14 16:01:32,519; DEBUG [Thread-2] org.netbeams.dsp.platform.matcher.Matcher: no match for node.
2009-02-14 16:01:32,520; DEBUG [Thread-2] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Deliverying DSP message to this component
> shutdown
> 2009-02-14 16:01:36,259; INFO  [startlevel job thread] org.netbeams.dsp.test.randomnumber.RandomNumberActivator: Stopping...
2009-02-14 16:01:36,260; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Unregistering component DSPTestRandomNumGen class class org.netbeams.dsp.test.randomnumber.RandomNumberDSPComponent
2009-02-14 16:01:36,260; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Bundle mapped to component name DSPTestRandomNumGen
2009-02-14 16:01:36,260; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Remove component DSPTestRandomNumGen
2009-02-14 16:01:36,260; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.ComponentManager: dettaching DSPTestRandomNumGen
2009-02-14 16:01:36,261; INFO  [startlevel job thread] org.netbeams.dsp.test.randomnumber.RandomNumberDSPComponent: Stopping Random Number DSP component
2009-02-14 16:01:36,262; INFO  [startlevel job thread] org.netbeams.dsp.wiretransport.client.osgi.DSPWireTransportClientActivator: WireTransportClient.Activator.stop()
2009-02-14 16:01:36,263; INFO  [startlevel job thread] org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient: Stopping component
2009-02-14 16:01:36,281; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Unregistering component DSPWireTransportClient class class org.netbeams.dsp.wiretransport.client.controller.DSPWireTransportHttpClient
2009-02-14 16:01:36,281; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Bundle mapped to component name DSPWireTransportClient
2009-02-14 16:01:36,281; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Remove component DSPWireTransportClient
2009-02-14 16:01:36,281; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.ComponentManager: dettaching DSPWireTransportClient
2009-02-14 16:01:36,282; INFO  [startlevel job thread] org.netbeams.dsp.platform.Activator: stop() invoked.
2009-02-14 16:01:36,285; INFO  [startlevel job thread] org.netbeams.dsp.platform.Platform: stop()
2009-02-14 16:01:36,286; INFO  [startlevel job thread] org.netbeams.dsp.platform.broker.MessageBroker: stop()
2009-02-14 16:01:36,286; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.ComponentManager: stop()
2009-02-14 16:01:36,286; INFO  [startlevel job thread] org.netbeams.dsp.platform.Platform: stop() completed.
2009-02-14 16:01:36,286; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Uninstalling bundles...
2009-02-14 16:01:36,286; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Uninstalling: DSPWireTransportClient
2009-02-14 16:01:36,301; INFO  [startlevel job thread] org.netbeams.dsp.platform.management.component.osgi.DSPBundleController: Uninstalling: DSPTestRandomNumGen
2009-02-14 16:01:36,311; INFO  [startlevel job thread] org.netbeams.dsp.platform.Activator: stop() completed.
```