
# Introduction 

The DSP Data Persistence bundle will be responsible to extract the properties of the DSP Message Content and save it to a persistence storage server. This bundle will include a set of infrastructural capabilities, as well as management of the sensor data through the use of a Web Browser. 

 * See revision r544 for the first draft of the persistence bundle

The persistence layer will consist on getting any DSP Message and saving them to the database, relating them to the type of payload. The process that will be implemented will include the following steps:

 # Get the payload of a given DSP Message and transform its payload, or the MessageContent, the POJO properties into JSON. This is the easiest way to retrieve the properties values in a very common way;
 # Relate the JSON value to the type of type of message content and the IP address of the producer DSP, and using JDBC, transmit the code to a local or remote MySQL database;
 # The values of the properties on the database are represented as Key-Valey Pair structure on the database. This will provide a generic infrastructure for properties of any given type of sensors;
 
Some administrative modules will be included in order to provide the view of the data being stored. This will categorize the type of sensors, their location, the modules installed, and so on.

# DSP Persistence Requirements = 

The DSP Persistence bundle would have to use a persistence server to save the collected data. Some functional and non-functional requirements are listed as follows:

 * Functional Requirements
  * The DSP Message Content instance from DSP Messages needs to be persisted without prior knowledge of their structure;
  * The persistence structure would not be changed as a new sensor data type is introduced to the sensor network;
  * There will be no access to the classes structure, nor changes to them. Therefore, a non-intrusive solution must be provided to any type of payload.

 * Non-functional Requirements
  * The properties to be saved are mostly formed by the properties of a DSP Message Content. The values must be uniquely identified and related to the DSP producer and the type of data;
  * The persistence storage must be able to accommodate distributed data collected from different sensors across the sensor network. Prior sensor registration is necessary though.

# Persistence Technology = 

After researching all types of different applications on the Database, the options on this research was to use a Key-Value Data Storage, an XML database storage or a Relational Database. Here is the evaluation results on each of those types of persistence media:

 * *Key-Value Pair Data Storage*: Although this type of storage is used for high volume of data, this technology is still new. Most of the data storages doesn't provide a Java driver yet, but provide access to the model using the REST protocol. Given that the data storage only relates properties and keys, they media would be a new challenge to the clients of this application, that is, the RTC research0ers. CouchDB and Project-Vermont would be two examples of good start on this technology. Other resources include:
 
  * http://highscalability.com/anti-rdbms-list-distributed-key-value-stores
  * http://randomfoo.net/2009/04/20/some-notes-on-distributed-key-stores 
  * http://wiki.apache.org/couchdb/Getting_started_with_Java
  * http://www.slideshare.net/mattetti/couchdb-perform-like-a-pr0n-star
  * http://project-voldemort.com/quickstart.php
  * http://cwiki.apache.org/confluence/display/CSDR/Index
  * http://tokyocabinet.sourceforge.net/javadoc/
  * http://tokyocabinet.sourceforge.net/spex-en.html
  * http://code.google.com/p/jcouchdb/wiki/Tutorial
  * http://hypertable.org/download.html
  * http://geekswithblogs.net/darrengosbell/articles/KVPsInDatabaseDesign.aspx

 * *Hybrid XML-Relational Database Systems* such as IBM's DB2 offers a persistence storage engine for XML, which would make sense to store any DSP Message Content that is developed. However, this approach would require a Database Administrator to write new queries and extract the information from the XML structure of the Message Content. Although the persistence of new data schema would be transparent, every new sensor data schema would have to go through the same process;

 * *Relational Database and Key-Value Pair Modeling*: this approach would be the most satisfactory for the requirement of this problem. Although the Key-Value pair approach is not as much suitable to the relational model because it hurts the ACID properties of atomicity of the key values, it provides a transparent way to collect the properties of the sensors data at runtime. Successful stories about this type of technology can be seen at http://bret.appspot.com/entry/how-friendfeed-uses-mysql. Other references on the topics can be found at:
 
  * http://geekswithblogs.net/darrengosbell/articles/KVPsInDatabaseDesign.aspx
  * http://bret.appspot.com/entry/how-friendfeed-uses-mysql
  * http://blog.hungrymachine.com/2008/04/14/mysql-stored-function-parsing-a-json-encoded-string/
  * http://snipplr.com/view/12598/mysql-json-schema-tree/
  * http://www.mysqlperformanceblog.com/2008/01/24/enum-fields-vs-varchar-vs-int-joined-table-what-is-faster/
  * http://www.devshed.com/c/a/MySQL/Database-Design-Using-KeyValue-Tables
 http://www.java2s.com/Code/Java/JPA/RetrieveOneToOneMappedEntity.htm

# Classifying the DSP Message Content and Relating to the Producing Sensor 

The process of identifying the generic content with a given sensor will be based on the different keys to associate the values:

 * *Identification of a Sensor* is given by the IP address of the sensor. This will be received in the Header of the DSP message as the Producer Identifier;
 
 * *Identification of the type of data* is given by the message content. This value will be another key to be used to classify the data type;

These values will be identifying the set of Key-Value Pairs for each of the properties sent of a given DSP Message. 

# Acquiring the properties of a DSP Message Content 

 * Configure the DSP Data Persistence using a bootstrap message;
 * Add a matcher rule to route messages on a given DSP to be persisted;

By using a matcher rule, messages are delivered to the Transient Persistence Layer. Here's an example of the debugging information after a message has been captured to the transient layer.

```
2009-05-10 22:35:07,798; INFO  [AWT-EventQueue-0] org.netbeams.dsp.persistence.model.TransientPersistenceLayer: Initializing the local transient persistence 
layer
2009-05-10 22:35:07,805; DEBUG [AWT-EventQueue-0] org.netbeams.dsp.persistence.model.TransientPersistenceLayer: Sensor location: 192.168.0.100:null,
null
2009-05-10 22:35:07,806; DEBUG [AWT-EventQueue-0] org.netbeams.dsp.persistence.model.TransientPersistenceLayer: Message ID: 
6e05464e-9f56-4ff5-834c-18ecdf96b719
2009-05-10 22:35:07,806; DEBUG [AWT-EventQueue-0] org.netbeams.dsp.persistence.model.TransientPersistenceLayer: Message Type: MeasureMessage
2009-05-10 22:35:07,807; DEBUG [AWT-EventQueue-0] org.netbeams.dsp.persistence.model.TransientPersistenceLayer: Message Content Type: SondeDataContainer
2009-05-10 22:35:07,807; DEBUG [AWT-EventQueue-0] org.netbeams.dsp.persistence.model.TransientPersistenceLayer: Stored at 05/10/2009 22:35:07
```

This layer will hold the messages until the database flusher "wakes up" to flush all the TRANSIENT messages into the database/data store. This delay is configured on the bootstrap message as usual (or via a query/update from the DSP Manager). 

```
2009-05-10 22:35:54,437; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Retrieving all transient messages to
 be flushed...
2009-05-10 22:35:54,438; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.model.TransientPersistenceLayer: Retrieving all messages on transient state
2009-05-10 22:35:54,439; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Preparing to transfer messages 1 
to database...
2009-05-10 22:35:54,439; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Sensor location: 192.168.0.100:null,
null
2009-05-10 22:35:54,440; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Message ID: 
6e05464e-9f56-4ff5-834c-18ecdf96b719
2009-05-10 22:35:54,440; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Message Type: MeasureMessage
2009-05-10 22:35:54,440; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Message Content Type: 
SondeDataContainer
2009-05-10 22:35:54,440; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Stored at 05/10/2009 22:35:07
2009-05-10 22:35:54,446; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Key: 
192.168.0.100:org.netbeams.dsp.ysi.SondeDataContainer
2009-05-10 22:35:54,678; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: value: 
{
  "sondeData": [
    {
      "samplingTimeStamp": {
        "time": 1242025949623,
        "timezone": "America/Los_Angeles"
      },
      "temp": 84.0,
      "cond": 32.0,
      "resist": 43.0,
      "sal": 62.0,
      "press": 442.0,
      "depth": 565.0,
      "ph": 12.0,
      "phmV": 62.0,
      "odoSat": 39.0,
      "odoConc": 48.0,
      "turbid": 45.0,
      "battery": 6.3
    },
    {
      "samplingTimeStamp": {
        "time": 1242025949645,
        "timezone": "America/Los_Angeles"
      },
      "temp": 87.0,
      "cond": 35.0,
      "resist": 45.0,
      "sal": 67.0,
      "press": 443.0,
      "depth": 565.0,
      "ph": 12.0,
      "phmV": 65.0,
      "odoSat": 39.0,
      "odoConc": 88.0,
      "turbid": 40.0,
      "battery": 5.0
    }
  ]
}

```

As one of the requirements is to have an persistent layer that handles any data type, this layer transforms the POJOS into JSON, and then might use the Key-Value Pair (KVP) data store to store the information. This next debug message shows the MouseActionsContainer being flushed into the Database.

```
2009-05-10 22:47:54,437; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Retrieving all transient messages 
to be flushed...
2009-05-10 22:47:54,438; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.model.TransientPersistenceLayer: Retrieving all messages on transient state
2009-05-10 22:47:54,439; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Preparing to transfer messages 
1 to database...
2009-05-10 22:47:54,439; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Sensor location: 
192.168.0.100:null,null
2009-05-10 22:47:54,440; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Message ID: 
9f56-4ff5-6e05464e-834c-b71918ecdf96
2009-05-10 22:47:54,440; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Message Type: MeasureMessage
2009-05-10 22:47:54,440; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Message Content Type: 
MouseActionsContainer
2009-05-10 22:47:54,440; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Stored at 05/10/2009 22:47:07
2009-05-10 22:47:54,446; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: Key: 
192.168.0.100:org.netbeams.dsp.demo.mouseactions.MouseActionsContainer
2009-05-10 22:47:54,678; DEBUG [pool-7-thread-1] org.netbeams.dsp.persistence.controller.DSPDataPersistence$DspDataFlusher: value: {
  "mouseAction": [
    {
      "x": 405,
      "y": 100,
      "button": "NONE",
      "event": "ENTERED"
    },
   {
      "x": 323,
      "y": 99,
      "button": "LEFT",
      "event": "CLICKED"
    },
    {
      "x": 322,
      "y": 99,
      "button": "NONE",
      "event": "MOVED"
    },
    {
      "x": 322,
      "y": 98,
      "button": "NONE",
      "event": "MOVED"
    }
  ]
}
```

# The Persistence Middleware Technology 

The middleware technology chosen needs to be compatible to the OSGi framework. At this moment, Knopflerfish does not run in good way, as described on the DynamicJava.org website. Since the data to be transmitted does not have to many different tables, one single and safe option is to use a regular JDBC connection to commit the collected data.

The DSP Data Persistence will need to be configured using the JDBC properties of the database system using the regular values such as Server IP address and communication URL. The frameworks that can be used to leverage could be the Java Persistence Api (JPA), OpenJPA, Hibernate 3, among others. The first selected project to be evaluated was hyperJAXB, but this project has been related to be not a good option because its low acceptance in the community.

Some of the outstanding problems related to JDBC usage on OSGi environment include the problems with the classloaders. References to different discussions are listed as follows:

 * http://blog.luminis.nl/roller/luminis/entry/jpa_persistence_in_osgi_with
 * http://blog.luminis.nl/luminis/resource/peter/jpa_in_osgi.zip
 * http://www.dynamicjava.org/projects/dynamic-jpa
 * http://www.dynamicjava.org/downloads/projects/dynamic-jpa/1.0.0/dynamic-jpa-example.zip

An example of configuration of the DSP Data Persistence using OpenJPA is given as follows:

```
                </provider>
                <mapping-file>mapping/orm.xml</mapping-file>
                <class>com.entity.Customer</class>
                <class>com.entity.Organization</class>
                <class>com.BillingAddress</class>
                <properties>
                        <property name="openjpa.Log"
                                value="DefaultLevel=WARN, Tool=INFO" />
                        <property name="openjpa.ConnectionURL"
                                value="jdbc:mysql://localhost:3306/wdp_jpa" />
                        <property name="openjpa.ConnectionUserName" value="root" />
                        <property name="openjpa.ConnectionDriverName"
                                value="com.mysql.jdbc.Driver" />
                        <property name="openjpa.ConnectionPassword" value="admin" />
                        <property name="openjpa.jdbc.SynchronizeMappings"
                                value="buildSchema(SchemaAction=add,deleteTableContents)" />
                </properties> 

```

One important finding is related to Hibernate on DSP. Here's the transcript for the solutions on using this technology on OSGi, discussed at http://sourceforge.net/forum/message.php?msg_id=2703976

----
Thank you all for you points! I've managed to make that working. Below are
the procedures I did:

1. Create a bundle including all hibernate jar files and jdbc driver; have
this bundle export packages net.sf.hibernate and net.sf.hibernate.cfg
2. Create an application bundle importing the above two packages.
3. In the application bundle, based on Mephisto33's suggestion, using get Resource
instead passing directly the configuration file.
    3a.However had to use property file instead of xml file because Hibernate
again complains about not being able to find mapping xml file.
    3b. I had to use getResource to read each of the mapping file and feed into
hibernate using addURL as follows:
```
      Properties props = new Properties();
      props.load(bc.getBundle().getResource("/hibernate.properties").openStream(
));

      URL url = bc.getBundle().getResource("/mapping/MyMapping.hbm.xml");
        
     Configuration config = new Configuration()
                        .addURL(url)
                        .setProperties(props);
```
4. After I did the above changes, hibernate still complains not being able
to find the persistent class. I realized it might be the class loading issue.
So according to Erik's suggestion, I added the following in the start mehod
of my application bundle:
```
       ClassLoader classLoader 
                getClass().getClassLoader();

        Thread.currentThread()
                .setContextClassLoader(classLoader);
```
Now it is working now. But I'm still not very happy with feeding hibernate
with mapping files one by one. Any ideas?
----

# Designing the Data Model = 

The relational model to store the data will use Key-Value Pair structure to store the properties of sensors. Configurations for a given project will relate the sensors and the DSP Components existent. Consider the relational model below:

http://i40.tinypic.com/8znwk1.jpg

Here's the complete SQL for the model.

```
-- 3/10/2009 22:53:40 PM

-- ----------------------------------

-- Alias: dsp-persistence at localhost

-- Database name: dsp-persistence

-- Host: localhost

-- Port number: 3306

-- Session ID: 1

-- Character set: utf8

-- Collation: utf8_bin





SET FOREIGN_KEY_CHECKS=0;



CREATE DATABASE `dsp-persistence`

  CHARACTER SET `utf8`

  COLLATE `utf8_bin`;



USE `dsp-persistence`;



/* Tables */

CREATE TABLE `configuration` (

  `configuration_id`   int(10) UNSIGNED AUTO_INCREMENT NOT NULL,

  `title`              varchar(255) NOT NULL,

  `description`        text,

  `creation_time`      timestamp NOT NULL DEFAULT '0000-00-00 00:00:00',

  `update_time`        timestamp NOT NULL DEFAULT '0000-00-00 00:00:00',

  `last_update_notes`  text,

  PRIMARY KEY (`configuration_id`)

) ENGINE = InnoDB;



CREATE TABLE `configuration_x_sensor_x_dsp_component` (

  `configuration_id`  int(10) UNSIGNED NOT NULL,

  `sensor_id`         int(10) UNSIGNED NOT NULL,

  `component_id`      int(10) UNSIGNED NOT NULL,

  `priority`          int(10) UNSIGNED,

  PRIMARY KEY (`configuration_id`, `sensor_id`, `component_id`)

) ENGINE = InnoDB;



CREATE TABLE `dsp_component` (

  `component_id`  int(10) UNSIGNED AUTO_INCREMENT NOT NULL,

  `name`          varchar(255) NOT NULL,

  `content_type`  varchar(255) NOT NULL,

  `file_name`     varchar(255) NOT NULL,

  PRIMARY KEY (`component_id`)

) ENGINE = InnoDB;



CREATE TABLE `sensor` (

  `sensor_id`   int(10) UNSIGNED AUTO_INCREMENT NOT NULL,

  `type_id`     int(10) UNSIGNED NOT NULL,

  `ip_address`  varchar(11) NOT NULL,

  `latitude`    float,

  `longitude`   int,

  PRIMARY KEY (`sensor_id`)

) ENGINE = InnoDB;



CREATE TABLE `sensor_data` (

  `sensor_id`      int(10) UNSIGNED AUTO_INCREMENT NOT NULL PRIMARY KEY,

  `content_type`   varchar(255),

  `sampling_time`  timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,

  `key`            varchar(255) NOT NULL,

  `value`          varchar(255) NOT NULL COMMENT 'This represents the value of the key.',

  PRIMARY KEY (`sensor_id`)

) ENGINE = InnoDB

  COMMENT = 'This sensor data is a key-value data table';



CREATE TABLE `sensor_type` (

  `type_id`  int(10) UNSIGNED AUTO_INCREMENT NOT NULL,

  `name`     varchar(255) NOT NULL,

  `url`      varchar(255) NOT NULL,

  PRIMARY KEY (`type_id`)

) ENGINE = InnoDB;



/* Indexes */

CREATE INDEX `current_dsp_component_fk`

  ON `configuration_x_sensor_x_dsp_component`

  (`component_id`);



CREATE INDEX `current_sensor_fk`

  ON `configuration_x_sensor_x_dsp_component`

  (`sensor_id`);



CREATE UNIQUE INDEX `file_name`

  ON `dsp_component`

  (`file_name`);



CREATE UNIQUE INDEX `ip_address`

  ON `sensor`

  (`ip_address`);



CREATE INDEX `sensor_data_content_type_index`

  ON `sensor_data`

  (`content_type`);



CREATE INDEX `sensor_data_Index_key_sampling_time`

  ON `sensor_data`

  (`sampling_time`);



CREATE INDEX `sensor_data_Index_pk`

  ON `sensor_data`

  (`sensor_id`);



CREATE INDEX `sensor_data_Index_sampling_time`

  ON `sensor_data`

  (`sampling_time`);



CREATE UNIQUE INDEX `name`

  ON `sensor_type`

  (`name`);



CREATE UNIQUE INDEX `url`

  ON `sensor_type`

  (`url`);



/* Foreign Keys */

ALTER TABLE `configuration_x_sensor_x_dsp_component`

  ADD CONSTRAINT `current_dsp_component_fk`

  FOREIGN KEY (`component_id`)

    REFERENCES `dsp_component`(`component_id`)

    ON DELETE CASCADE

    ON UPDATE NO ACTION;



ALTER TABLE `configuration_x_sensor_x_dsp_component`

  ADD CONSTRAINT `current_sensor_fk`

  FOREIGN KEY (`sensor_id`)

    REFERENCES `sensor`(`sensor_id`)

    ON DELETE CASCADE

    ON UPDATE NO ACTION;



ALTER TABLE `configuration_x_sensor_x_dsp_component`

  ADD CONSTRAINT `current_x_configuration_fk`

  FOREIGN KEY (`configuration_id`)

    REFERENCES `configuration`(`configuration_id`)

    ON DELETE CASCADE

    ON UPDATE NO ACTION;



ALTER TABLE `sensor`

  ADD CONSTRAINT `sensor_x_type_fk`

  FOREIGN KEY (`type_id`)

    REFERENCES `sensor_type`(`type_id`)

    ON DELETE CASCADE

    ON UPDATE NO ACTION;



ALTER TABLE `sensor_data`

  ADD CONSTRAINT `sensor_data_x_sensor_fk`

  FOREIGN KEY (`sensor_id`)

    REFERENCES `sensor`(`sensor_id`)

    ON DELETE CASCADE

    ON UPDATE NO ACTION;


```