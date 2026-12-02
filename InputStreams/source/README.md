# Exploring Connectors in Source Windows
## Overview
In SAS Event Stream Processing, connectors run inside the ESP server, whereas adapters run in their own address space. Both are vital because they serve as the interface between external data systems and your streaming analytics engine, enabling real-time ingestion from a wide variety of sources (for example, sensors through MQTT, logs through Kafka, files on disk, or live video streams through Real-Time Streaming Protocol).

In a Kubernetes environment, SAS Event Stream Processing supports all connectors. If an adapter has a corresponding connector, use the connector. Connectors are better suited for the dynamic, distributed nature of Kubernetes, where resource management and scaling are automated. For more information, see [Connectors and Adapters](https://go.documentation.sas.com/doc/en/espcdc/default/espca/p0is3bfhfaon4nn1wopxmcbs61nx.htm).

Understanding connectors is important for new users of SAS Event Stream Processing. Nearly every real-world application begins with loading data into the system. This example project is designed to help new users visualize and explore how SAS Event Stream Processing handles this through a set of connector configurations. There are two types of connectors: publisher and subscriber connectors. Subscriber connectors send events out of a project, and publisher connectors bring events from external sources into Source windows. This project focuses only on publisher connectors. You can load this project into SAS Event Stream Processing Studio or deploy it directly through XML.

For more information about how to install and use example projects, see [Using the Examples](https://github.com/sassoftware/esp-studio-examples#using-the-examples).  

## Workflow

The following figure shows the workflow diagram of the project:

![image-20250708160552348](img/image-20250708160552348.png)	  

Source windows:
- The Source_MQTT window consumes messages from MQTT. 
- The Source_Eventhub window receives events from Azure Event Hub.
- The Source_Kafka window consumes messages from Kafka.
- The Source_CSV window reads data from a CSV file.
- The Source_video window streams data in from a video file.
- The Source_timed window generates data on a timed interval.  

Counter windows have been added to verify how many events are flowing through the project based on each Source window's settings. 

Some connectors are inactive by default in this project and should be activated as each example is explored. Examples that require configured and active external messaging environments do not execute when activated. These examples are shown only to help with future configurations. 

### Source_CSV

The Source_CSV window shows how to ingest data into SAS Event Stream Processing using the file and socket connector. This is one of the most common and flexible ways to bring in structured data from a flat file. In this example, the input file is a CSV file containing timestamped geographic data points such as longitude and latitude.

Explore the settings for the Source_CSV window by doing the following steps:

1. Open the project in SAS Event Stream Processing Studio and select the Source_CSV window.
2. In the right pane, expand **State and Event Type**. Notice that **Automatically generate the key field** is selected.   
![image-20250709130543764](img/image-20250709130543764.png)  
**NOTE:** Automatically generated keys simplify data preparation by guaranteeing uniqueness without manual oversight. All key fields must be unique within a SAS Event Stream Processing project. Duplicate key fields can corrupt data and result in unpredictable behavior.

3. Expand **Input Data (Publisher) Connectors**. Notice the different types of connectors:
      - `iss_input`: This connector reads the file from beginning to end once. It is useful for batch-style loading.
      - `iss_input_repeat`: This connector repeats the file input a specified number of times (for example, repeatcount = 100). It is useful for simulations or testing with looped input data.
      - `iss_input_rate`: This connector adds a pacing mechanism to simulate streaming input (for example, rate = 1 record per second). It is useful for defining the rate at which events are injected into the stream.
           
      **NOTE:** You can view a connector's configuration by selecting the connector from the table, and then clicking ![edit](img/edit.png). These connectors are set to inactive by default. You can activate one or more connectors depending on your scenario.
4. Expand **Subscriber Connectors**. Notice that this window includes a different type of connector. The MQTToutput connector is configured as a subscriber connector. Subscriber connectors output data from a project to an external file or system. The `MQTToutput` connector should be activated only when testing the Source_MQTT example. The `TCP/IP port 1883` must be open on your system to connect to the MQTT broker.
6. Click ![Output Schema](img/output-schema-icon.png "Output Schema"). The following fields are included:
      - `key`: A unique identifier for each record
      - `dt`: A date field parsed using a specified format
      - `long`: Longitude
      - `lat`: Latitude

### Use Case

The file and socket connector is used for the following scenarios:

- Loading historical data during development
- Simulating real-time feeds using repeat and rate options
- Testing schemas and downstream logic before deploying with live connectors

### Test the Source_CSV Window and View the Results	
1. Activate the connector(s) that you want to use.
2. Click **Enter Test Mode**.
3. In the left pane, select the Source_CSV and Counter_CSV windows.
4. Click **Run Test**.

The output tab should look similar to the figure below: 

![image-20250709151235772](img/image-20250709151235772.png)

### Source_timed

The Source_timed window shows how to use the timer connector to generate synthetic data at regular intervals. This is useful for testing, monitoring time-based behaviors, or simulating periodic events in a streaming environment without relying on an external data source.

Explore the settings for the Source_timed window by doing the following steps:
1. Open the project in SAS Event Stream Processing Studio and select the Source_timed window.
2. Expand **Input Data (Publisher) Connectors**. Notice the connector named `timer_connector`. 
3. Select `timer_connector` from the table, and then click ![edit](img/edit.png). In the **Connector Configuration** window, notice the following properties:
   - `Connector type`: The type is **Timer Connector**, which indicates that the connector is time-based.
   - `Basetime`: This property is set to **2020-06-08 00:56:00**, which is the starting point for the simulated time field. This eanbles repeatable tests.
   - `Interval`: The interval is set to **60**, which means that events are generated every 60 seconds.
   - `Unit`: The unit is **second**, which works together with the set interval to specify its units.
4. Click **All properties...**
   - `label`: This is set to **minutely**. This is a fixed string value for the label field in each record.  
6. Click **OK** to exit the **Connector Configuration** window.
7. Click ![Output Schema](img/output-schema-icon.png "Output Schema"). The following fields are included:
    - `id`: A unique identifier for each generated record
    - `time`: A timestamp value associated with the generated event
    - `label`: A string label that describes or categorizes the event   

### Use Case

The Source_timed window is used for the following scenarios:

- Testing logic in pattern windows, aggregations, and joins that depend on event timing
- Monitoring latency or throughput using predictable input rates
- Simulating heartbeat events for pipeline activity verification
- Driving scheduled processing in demonstrations or training sessions when no live data is available

### Test the Source_timed Window and View the Results

1. Make sure `timer_connector` is activated.
2. Click **Enter Test Mode**.
3. In the left pane, select the Source_timed and Counter_timed windows.
4. Click **Run Test**.
   

The output tab should look similar to the figure below:

![image-20250709150143448](img/image-20250709150143448.png)	

### Source_Kafka

The Source_Kafka window shows how to configure a Source window to receive streaming messages from an external Kafka system. Apache Kafka is a widely used messaging platform designed for high-throughput, fault-tolerant, real-time data streams. Kafka connectors are useful for integrating SAS Event Stream Processing with enterprise-grade streaming pipelines where Kafka acts as the central event broker.

**NOTE:** This project ships with placeholder connection values and the connectors are disabled. You must supply the details of your own Kafka system before the window works. For more information, see [Configure the Kafka Connectors](#configure-the-kafka-connectors).

Explore the settings for the Source_Kafka window by doing the following steps:

1. Open the project in SAS Event Stream Processing Studio and select the Source_Kafka window.
2. Expand **Input Data (Publisher) Connectors**. Notice that both connectors are inactive by default:
   - `kafkainCurrent`: This connector reads new messages available to the consumer group that you specify.
   - `kafkainAll`: This connector reads all partitions from the beginning of the Kafka topic.

   Both connectors contain placeholder values (for example, `<YOUR-NAMESPACE>` and `<YOUR-EVENT-HUB-NAME>`) in place of the Kafka host, topic, and credentials.
3. Click ![Output Schema](img/output-schema-icon.png "Output Schema"). Fields include:
   - `index`: A unique identifier or offset for each Kafka message.
   - `message`: The content of the Kafka message, which is treated as an opaque string. The message is usually formatted in JSON.

### Use Case

The Kafka source connectors are used for the following scenarios:

- Ingesting large-scale event data from operational systems
- Streaming logs, sensor readings, financial transactions, or telemetry data
- Integrating with enterprise pipelines already built on Kafka or Azure Event Hubs
- Supporting real-time analytics on live data as it flows through the Kafka stream

### Configure the Kafka Connectors

Replace the placeholders in each connector that you plan to use. This example is written for Azure Event Hubs in Kafka compatibility mode. If you are using a different Kafka system, adjust the security settings to match it.

| Placeholder                | Usage                   | Value                                                |
| -------------------------- | ---------------------------------- | ------------------------------------------------------------ |
| `<YOUR-NAMESPACE>`         | `kafkahostport` and connection string | The name of your Event Hubs namespace. The host is `<namespace>.servicebus.windows.net:9093`. |
| `<YOUR-EVENT-HUB-NAME>`    | `kafkatopic`and `EntityPath`         | The name of your event hub. In Kafka compatibility mode, the event hub name is the Kafka topic. |
| `<YOUR-POLICY-NAME>`       | `SharedAccessKeyName`              | The name of a shared access policy with **Listen** permissions. |
| `<YOUR-SHARED-ACCESS-KEY>` | `SharedAccessKey`                  | The primary or secondary key for the policy.                |
| `<YOUR-CONSUMER-GROUP-ID>` | `kafkaconsumergroupid`             | The ID of the consumer group that the connector uses.              |

To ensure best practices, do the following:

- Leave `sasl.username=$ConnectionString` exactly as written. It is a literal value that Azure requires, not a placeholder.
- Verify that `ssl.ca.location` points to a valid CA certificate bundle on your ESP server. The default value is `/etc/pki/tls/cert.pem`, and it applies to RHEL-based systems. On Debian or Ubuntu, use `/etc/ssl/certs/ca-certificates.crt`.
- Do not commit real keys or connection strings to source control.

### Test the Source_Kafka Window and View the Results

This Source window is defined in the project, but it does not function until an external Kafka system is configured and running. Ensure that the following criteria are met before attempting to test the Source_Kafka window:

- The placeholder values in the connector are replaced with your own settings.
- The Kafka broker must be reachable from the ESP server.
- The authentication settings must match the settings expected by the Kafka system.
- The topic and partition configuration must align with the available Kafka setup.

To run the Source_Kafka window, do the following:

1. Replace the placeholders in the `kafkainCurrent` or `kafkainAll` connector, as described in [Configure the Kafka Connectors](#configure-the-kafka-connectors).
2. Activate the connector that you configured.
3. Click **Enter Test Mode**.
4. In the left pane, select the Source_Kafka and Counter_Kafka windows.
5. Click **Run Test**.

The output tab should look similar to the figure below:

![image-20250709145339311](img/image-20250709145339311.png)

### Source_MQTT

The Source_MQTT window demonstrates how to configure SAS Event Stream Processing (ESP) to receive messages over the MQTT protocol. MQTT is a lightweight publish or subscribe messaging protocol commonly used in IoT applications due to its low overhead and ease of use. This Source window is useful for streaming data into ESP from MQTT-compatible devices, brokers, or simulated publishers. The TCP/IP port 1883 must be open for communication on your system in order to connect to the MQTT broker.

Explore the settings for the Source_MQTT window by doing the following steps:

1. Open the project in SAS Event Stream Processing Studio and select the Source_MQTT window.
2. Expand **Input Data (Publisher) Connectors**. Notice the connector named `MQTTinput`.
3. Select `MQTTinput` from the table, and then click ![edit](img/edit.png). In the **Connector Configuration** window, notice the following properties:
   - `Connector type`: The type is **MQTT Connector**.
   - `Mqtthost`: This is set to **test.mosquitto.org**, which specifies the public MQTT broker.
   - `Mqtttopic`: This is set to **ExampleforESP**, which is the topic that the connector subscribes to.
   - `Mqttqos`: This is set to **0**, which means the Service level is set to fire and forget.
   - `Mqttmsgtype`: This is set to **opaquestring**, which makes the connector treat incoming messages as a raw string.  
4. Click ![Output Schema](img/output-schema-icon.png "Output Schema"). The following fields are included:
      - `key`: A unique identifier for each incoming message.
      - `topic`: The name of the MQTT topic on which the message was received.
      - `message`: The payload of the message that is treated as an opaque string.

### Use Case

MQTT source connectors are used for the following scenarios:  
- Ingesting IoT sensor data from edge devices
- Receiving telemetry from low-power, intermittently connected clients
- Demonstrating event flow in low-bandwidth scenarios
- Learning or testing publish or subscribe patterns using public or local brokers

### Test the Source_MQTT Window and View the Results

This Source window alone does not display any data unless a publisher is actively sending messages to the ExampleforESP topic on the public broker at `test.mosquitto.org`. This project includes a built-in MQTT subscriber connector that is attached to a CSV Source window, which acts as a publisher.

To see data flow through the MQTT topic and into this window, do the following:
1. Select the Source_CSV window.
2. Expand **Input Data (Publisher) Connectors**.
3. Activate the `iss_input_repeat` connector by selecting the check box under the **Active** column. This connector enables you to observe individual messages that flow through the system. The pacing of the connector is helpful for debugging, demonstrations, and learning.
4. Expand **Subscriber Connectors**.
5. Select the check box under the **Active** column.

To run the Source_MQTT window, do the following:
1. Ensure that the `MQTTinput` connector is activated.
2. Click **Enter Test Mode**.
3. In the left pane, select the Source_MQTT and Counter_MQTT windows.
4. Click **Run Test**.	

The output tab should look similar to the figure below: 

![image-20250709144358475](img/image-20250709144358475.png)

### Source_Eventhub

The Source_Eventhub window shows how to receive streaming data from Azure Event Hubs. Azure Event Hubs is a highly scalable, cloud-based data streaming platform. Azure Event Hubs is designed for ingesting millions of events per second from connected devices, services, or applications. Its design makes it an excellent source for real-time analytics pipelines in SAS Event Stream Processing. This window is useful when integrating SAS Event Stream Processing with cloud-hosted event sources, such as IoT telemetry, application logs, or metrics produced by Azure-native services.

**NOTE:** This project ships with placeholder connection values, placeholder schema fields, and a disabled connector. You must supply your own Event Hub details and update the schema to match your JSON messages for the window to work. For more information, see [Configure the Source_Eventhub Window](#configure-the-source_eventhub-window).

Explore the settings for the Source_Eventhub window by doing the following steps:

1. Open the project in SAS Event Stream Processing Studio and select the Source_Eventhub window.
2. Expand **Input Data (Publisher) Connectors**. Notice the connector named `EventhubInput`.
3. Select `EventhubInput` from the table, and then click ![edit](img/edit.png). In the **Connector Configuration** window, notice the following properties:
   - `Connector type`: The type is **Microsoft Azure Event Hubs Connector**.
   - `Eventhubsconnectionstring`: Contains the connection string needed to authenticate and connect to your Azure Event Hub. In this example, it contains placeholders for the namespace, shared access policy name, and key.
   - `Eventhubspath`: The name of the Event Hub to consume messages from. In this example, it is set to the placeholder `<YOUR-EVENT-HUB-NAME>`.
   - `Eventhubsconsumergroup`: The consumer group that tracks offset and session state. In this example, it is set to the placeholder `<YOUR-CONSUMER-GROUP>`.
   - `Eventhubspartition`: This is set to **0**, which specifies the partition to read from.
   - `Eventhubsformat`: This is set to **eventhubsjson** so that the connector parses each incoming message as JSON and maps its keys to the fields in the window schema.
4. Click **All properties...**
   - `Eventhubsincludeindex`: This is set to **true**, which ensures that the message index is included in the stream.
5. Click **OK** to exit the **Connector Configuration** window.
6. Click ![Output Schema](img/output-schema-icon.png "Output Schema"). The following fields are included:
   - `index`: A numeric identifier that corresponds to the event's position in the Event Hub stream. This is the key field and is populated by the connector.
   - `YOUR_JSON_FIELD_1`, `YOUR_JSON_FIELD_2`, `YOUR_JSON_FIELD_3`: Example fields that you must replace. Because the connector parses JSON, each field name must match a key in your messages, and each field type must match the type of that key's value.

### Use Case

Event Hub connectors are used for the following scenarios:

- Connecting to high-volume telemetry or log data pipelines hosted in Azure
- Integrating ESP with cloud-first applications or IoT deployments using Azure IoT Hub (which can route data into Event Hubs)
- Performing real-time monitoring and alerting on event data from applications, services, or devices

### Configure the Source_Eventhub Window

You must complete the following steps before you test the Source_Eventhub window.

1. Replace the connector placeholders. In the `EventhubInput` connector, replace the following values:

| Placeholder                | Property                    | Value                                                |
| -------------------------- | --------------------------- | ------------------------------------------------------------ |
| `<YOUR-NAMESPACE>`         | `eventhubsconnectionstring` | The name of your Event Hubs namespace.                       |
| `<YOUR-POLICY-NAME>`       | `eventhubsconnectionstring` | The name of a shared access policy with **Listen** permissions. |
| `<YOUR-SHARED-ACCESS-KEY>` | `eventhubsconnectionstring` | The primary or secondary key for the policy.                |
| `<YOUR-EVENT-HUB-NAME>`    | `eventhubspath`             | The name of your Event Hub.                                  |
| `<YOUR-CONSUMER-GROUP>`    | `eventhubsconsumergroup`    | The ID of the consumer group that the connector uses.              |

2. To update the schema, do the following: 
    1. Select the Source_Eventhub window and click ![Output Schema](img/output-schema-icon.png "Output Schema").
    2. Keep the `index` field as the key and delete `YOUR_JSON_FIELD_1`, `YOUR_JSON_FIELD_2`, and `YOUR_JSON_FIELD_3`.
    3. Add one field for each key in your JSON messages. The field name must match the JSON key, and the field type must match the value type (for example, `string`, `double`, or `int64`).
This example uses the `eventhubsjson` format, so the window schema must describe your JSON messages. A schema with a single opaque `message` string field does not work with this format.

To ensure best practices, do the following:
- Flatten the payload upstream, or change `Eventhubsformat` to **opaque** and use a schema with a single string field. Nested JSON objects and arrays do not map to a flat schema.
- Verify the partition setting. This example reads partition **0**.
- Do not commit real keys or connection strings to source control.

### Test the Source_Eventhub Window and View the Results

The Source_Eventhub window does not function unless a valid, externally configured Azure Event Hub is available and properly set up. Ensure that the following criteria are met before testing the Source_Eventhub window:

- The placeholder values in the connector are replaced with your own settings.
- The schema fields match the keys and value types in your JSON messages.
- The connection string must point to a real Event Hub instance in Azure.
- The Event Hub must be actively receiving and holding event data for SAS Event Stream Processing to consume.
- The ESP server must have internet access and proper networking permissions to reach the Azure endpoint.
- The connector is set to inactive by default to avoid connection errors during deployment in environments without access to Azure.

To run the Source_Eventhub window, do the following:

1. Replace the connector placeholders and update the schema as described in [Configure the Source_Eventhub Window](#configure-the-source_eventhub-window).
2. Activate the `EventhubInput` connector.
3. Click **Enter Test Mode**.
4. In the left pane, select the Source_Eventhub and Counter_Eventhub windows.
5. Click **Run Test**.

The output tab should look similar to the figure below:

![image-20261120111110084](img/image-20261120111110084.png)

### Source_video

The Source_video window is designed to demonstrate how to ingest video frames into an ESP project using the video capture connector. This window is typically used for computer vision and image processing tasks where video data must be analyzed in real or near real time. Even though the connector supports both camera and file-based input, this example uses a local video file for simplicity and repeatability.

Explore the settings for the Source_video window by doing the following steps:
1. Open the project in SAS Event Stream Processing Studio and select the Source_video window.
2. Expand **Input Data (Publisher) Connectors**.
3. Select video_publisher from the table, and then click ![edit](img/edit.png). In the **Connector Configuration** window, notice the following properties:
      - `Connector type`: The type is **Video Capture Connector**.
      - `Filename`: This is set to **@ESP_PROJECT_HOME@/test_files/intersection.mp4**, which is the path to the input video file.
      - `Publishformat`: This is set to **wide**, which formats each frame as a single record with the entire image in the blob field.
4. Click **All properties...**
      - `inputrate`: This is set to **10** and specifies the desired frame rate in units of frames per second.
      - `repeatcount`: This is set to **999**, which makes the video file repeat multiple times to simulate a continuous feed.
      - `resize_x` and `resize_y`: Resizes each frame to a resolution of `resize_x` by `resize_y` pixels before it is published.
      - `blocksize`: This is set to **1**, which means that one frame is published per batch.
5. Click **OK** to exit the **Connector Configuration** window. 
6. Click ![Output Schema](img/output-schema-icon.png "Output Schema"). Fields include:
      - `id`: A unique identifier for each frame
      - `image`: A large, binary object containing the raw video frame data

### Use Case

Video capture connectors are used for the following scenarios:

- Real-time video analytics such as object detection, motion tracking, or license plate recognition
- Streaming camera feeds from RTSP-compatible devices like IP cameras
- Simulating video input using repeatable file-based sources for development and testing
- Demonstrating computer vision models and their deployment in an event stream processing pipeline

### Test the Source_video Window and View the Results

The video capture connector is declared but set to inactive by default. This allows users to enable it manually when they are ready to run the window. The connector expects that the specified video file exists at the given path and is accessible to the ESP server.

To run the Source_video window, do the following:
1. Make sure the video_publisher connector is activated.
2. Click **Enter Test Mode**.
3. In the left pane, select the Source_video and Counter_video windows.
4. Click **Run Test**.	

The output tab should look similar to the figure below: 
![image-20250709143855068](img/image-20250709143855068.png)	

### Video Credits and Copyright



| File Name          | Copyright                                      | Notes                                        |
| ------------------ | ---------------------------------------------- | -------------------------------------------- |
| `intersection.mp4` | © 2024 SAS Institute Inc. All Rights Reserved. | To be used only in the context of this demo. |

### Video and Image Restrictions

The videos and images provided in this example are to be used only with the project provided. Using or altering these videos and images beyond the example for any other purpose is prohibited.

## Additional Resources
For more information, see the following:

- [SAS Help Center: Overview to Source Windows](https://go.documentation.sas.com/doc/en/espcdc/default/espcreatewindows/p1h7eov9msvacmn1st88y7nlun1e.htm)
- [Python Connector Example](https://github.com/sassoftware/esp-studio-examples/tree/main/InputStreams/python_connector)
- [Lua Connector Example](https://github.com/sassoftware/esp-studio-examples/tree/main/InputStreams/lua_connector)
- [Connector Orchestration Example](https://github.com/sassoftware/esp-studio-examples/tree/main/InputStreams/connector_orchestration)