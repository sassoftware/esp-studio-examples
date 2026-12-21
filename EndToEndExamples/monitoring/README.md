# ESP Monitoring Metrics
## Overview
Monitoring metrics help you assess overall system health, identify performance bottlenecks, and understand resource usage. This example is designed to demonstrate those capabilities. The example runs a project that sorts arrays that contain three-digit numbers and extracts the five smallest values. This process exposes metrics such as window processing rates, Lua memory usage, server CPU usage, and window CPU usage. 

---
**NOTE:** There are metrics capabilities not included in this project, such as window throttling, Python memory usage, GPU usage, and connector latency. Use this example with SAS Event Stream Processing 2026.12 and later.

---

For more information about how to install and use example projects, see [Using the Examples](https://github.com/sassoftware/esp-studio-examples#using-the-examples). 
 
## Source Data
The Numbers window is a Source window that uses a Python connector named `three_digit_number_generator`. For each event, the connector generates 100
three-digit numbers and stores them in an array for downstream windows.

## Workflow
The following figure shows the diagram of the project:

![Diagram of the project](img/esp-metrics-example.png "Diagram of the project")  

### Numbers

The Numbers window streams arrays of 100 three-digit numbers to the Fast_Sorter and Slow_Sorter windows. The
`three_digit_number_generator` connector is configured to publish one event per second for 180 seconds.

Explore the schema of the Numbers window by doing the following steps:
1. Open the project in SAS Event Stream Processing Studio and select the Numbers window.
2. In the right pane, click <img src="img/output_schema.png" alt="Output Schema icon" height="18">. Notice the window has the following schema:
  - `id`: An auto-incrementing ID for the event.
  - `numbers`: An array of three-digit numbers.

### Slow_Sorter

The Slow_Sorter window is a Python window that sorts each incoming array of 100 numbers using pancake sort, a relatively slow sorting algorithm.
It returns an event containing the sorted array in the `numbers` field.

Explore the settings of the Slow_Sorter window by doing the following steps:
1. Open the project in SAS Event Stream Processing Studio and select the Slow_Sorter window.
2. In the right pane, click the **Output Schema** icon <img src="img/output_schema.png" alt="Output Schema icon" height="18">. Notice the window has the following schema:
  - `id`: This is the same ID that was in the incoming event.
  - `numbers`: The sorted array of 100 numbers.
3. In the right pane, click the **Code** icon <img src="img/code_icon.png" alt="Code icon" height="18">. Notice the function definition:
```
def get_number_of_swaps():
    return {"value": number_of_swaps}
```
This window demonstrates one way to define and expose a custom metric. The `get_number_of_swaps` function supports the `number_of_swaps` metric, which is published intermittently.

### Fast_Sorter

The Fast_Sorter window is a Python window that has the same purpose as Slow_Sorter, but it uses Python's built-in `list.sort()` method. It does not have custom metrics. Because it is faster than Slow_Sorter, its output is used by the downstream windows. Slow_Sorter has no outgoing edges.

### Inefficient_Smallest

The Inefficient_Smallest window is a Lua window that is intended to extract the five smallest numbers from the input array and
put them in the output event's `smallest_5` field. Its code has two intentional bugs:
1. It iterates over all of `data.numbers` rather than stopping after five values
2. It appends to a growing list, `smallest_5`, instead of creating a new list for each event.
  
The resulting memory growth is visible in this window's `memory_lua` metric. For more information, see [Memory Lua Values](#lua-memory-values).

Explore the schema of the Inefficient_Smallest window by doing the following steps:
1. Open the project in SAS Event Stream Processing Studio and select the Inefficient_Smallest window.
2. In the right pane, click the **Output Schema** icon <img src="img/output_schema.png" alt="Output Schema icon" height="18">. Notice the window has the following schema:
  - `id`: This is the same ID that was in the incoming event.
  - `smallest_5`: The output array that contains more than five numbers because of the bugs described above.

### Efficient_Smallest

The Efficient_Smallest window is a Lua window that has the same purpose as Inefficient_Smallest, but without the bugs. The Efficient_Smallest window demonstrates a second way to define and expose a custom metric. 

Explore the settings of the Efficient_Smallest window by doing the following steps:
1. Open the project in SAS Event Stream Processing Studio and select the Efficient_Smallest window.
2. In the right pane, click the **Properties** icon <img src="img/properties_icon.png" alt="Properties icon" height="18"> and expand **Subscriber Connectors**. Notice the `smallest_5_connector` that is a file and socket connector.
3. In the right pane, click the **Code** icon <img src="img/code_icon.png" alt="Code icon" height="18">. Notice the following code:
```
if smallest < 105 then
    esp_publishMetric({
        name="small_values",
        description="Reports when we see especially small values.",
        value={value = smallest},
        category="functional"
        })
end
```
This code publishes a `small_values` metric on demand whenever the window encounters a number below 105. The `smallest_5_connector` writes its output to a file in the project's output directory.

### Smallest_Store

The `Smallest_Store` window is a copy window that stores the output from the Efficient_Smallest window. It retains up to ten events, each containing
the five smallest numbers from an input event generated by the Numbers window.

## Viewing the Project's Monitoring Configuration

To access the monitoring configuration for the project, do the following:
1. Click <img src="img/cq_monitor_icon.png" alt="MONITORING ICON" title="Monitoring Icon" height="18">. In the right pane, notice that most metrics are enabled.
2. Expand **Latency Metrics** and click **Configure latency metrics**. Notice that two latency metrics, `latency_slow` and `latency_fast`, have been configured.

![Monitoring Pane](img/monitoring-pane.png "Monitoring Pane")  

## Test the Project and View the Results

When monitoring metrics are enabled for a project, ESP Studio automatically creates a continuous query for metrics. To view metrics data, do the following:
1. Click **Enter Test Mode**.
2. From the **Continuous query** drop-down, select `cq_monitoring`.
3. Select **Select all windows**.
4. Click **Run Test**.

### Results from the cq_main Continuous Query

Each window's output stream is displayed as a tab. The following figure shows the **cq_main/Efficient_Smallest** tab. The values in each `smallest_5` array are sorted in ascending order.  
![Efficient Smallest Results](img/cqmain-efficient-smallest.png "Efficient Smallest Results")  

### Results from the cq_monitoring Continuous Query

The following figures show selected metrics from the **cq_monitoring/w_metrics** tab. Each figure is filtered to display one or more related metrics. To display the columns and records that you want to examine, do the following:
1. Click the three dots next to any column heading (for example, **value**) and select **Columns**.
2. Select the check boxes for the columns that you want to display and unselect the remaining check boxes.
3. Click the three dots next to the heading of the column that you want to filter and select **Filter**.
4. Specify the filter conditions and click **Filter**. Repeat steps 3 and 4 for each additional column that you want to filter.

For example, to match the view in [Window Rate and Window Compute Rate Values](#window-rate-and-window-compute-rate-values), display the `type`, `value`, `window`, and `timestamp` columns. In the `window` column filter, select **Contains**, enter `Sorter`, and click **Filter**. In the `type` column filter, set two **Is equal to** conditions: one for `window-rate` and one for `window-compute-rate`. Combine the conditions with OR, and then click **Filter**.

#### Window Rate and Window Compute Rate Values

![Window Rate and Window Compute Rate Values](img/window-rate.png "Window Rate  and Window Compute Rate Values")  

The `window_rate` and `window_compute_rate` metrics measure different aspects of the project's performance. Because the source connector generates one event per second, neither sorter's long-term `window_rate` can exceed `1.0`. This metric reports the rate of events flowing through a window, whereas `window_compute_rate` measures how quickly a window processes the events that it receives.
In the run shown, the `current` compute rate was about 3,700 to 4,300 events per second for `Fast_Sorter` and about 1,000 to 1,200 events per second for `Slow_Sorter`. Compute rates vary with hardware and system load.

#### Window Count Values

![Window Count Values](img/window-count.png "Window Count Values")  
The `window_count` metric shows that `Smallest_Store` retains 10 events even when new events arrive, as specified by its retention policy.

#### Window CPU Values

![Window CPU Values](img/window-cpu.png "Window CPU Values")  
The `window_cpu` metric shows the CPU usage for each window. Notice that the two inefficient windows, Slow_Sorter and Inefficient_Smallest, use more CPU than their efficient counterparts.

#### Connector State Values

![Connector State Values](img/connector-state.png "Connector State")  
This figure shows the `connector_state` metric for the `three_digit_number_generator` connector along with the server's `uptime` and the connector's `connector_rate` and `connector_compute_rate` values. Around 180 seconds, the connector stops publishing events and its state changes to `finished`. Afterward, it stops publishing `connector_rate` and `connector_compute_rate` values.

#### Connector Rate and Connector Compute Rate Values

![Connector Compute Rate Values](img/connector-compute-rate.png "Connector Compute Rate Values")  
This figure shows the `connector_rate` and `connector_compute_rate` metrics for the `smallest_5_connector`. The `connector_rate` is one event per second, whereas its `connector_compute_rate` is approximately 20,000 events per second. The latter is a calculated rate, not the actual output rate; it indicates the connector's approximate processing capacity in this environment in events per second.

#### Event Latency Values

![Event Latency Values](img/latency.png "Event Latency Values")  
The `latency_slow` and `latency_fast` metrics compare the amount of time it takes for an event to travel from the Numbers window and through each sorter. The minimum latency per three-second reporting interval is approximately 0.3 milliseconds for `Fast_Sorter` and 2 milliseconds for `Slow_Sorter`. Each metric records three completed trips per interval. Because there are no intermediate windows, most of the latency can be attributed to the sorters. For more complex projects, latency metrics help analyze event flows across longer paths of multiple windows.

#### Lua Memory Values

![Lua Memory Values](img/memory-lua.png "Lua Memory Values")  
The highlighted `memory_lua` rows show the `Inefficient_Smallest` window's current memory usage rising from 393 to 443 KiB. The Efficient_Smallest window uses less memory and does not show memory usage growth.

#### Custom Metrics Values

![Custom Metrics Values](img/custom.png "Custom Metrics Values")  
For the custom metrics, the `trigger` value is `regular` for each `number_of_swaps` record and `instant` for each `small_values` record. This indicates that the `number_of_swaps` is reported at regular intervals, whereas `small_values` is published when the `Efficient_Smallest` logic encounters a value less than 105.

#### System-Level Metrics

![Server CPU and memory metrics](img/system-level-1.png "Server CPU and Memory Metrics")

![Server uptime and project state metrics](img/system-level-2.png "Server Uptime and Project State Metrics")

There are several metrics for monitoring the ESP server and project at the system level. These are `cpu`, `memory`, `project_state`, and `uptime`. These metrics are used to see how long the ESP server has been running, the percentage of CPU used by the server, the server's memory usage, and the current state of the project (for example, `running` or `failed`). For more information, see [System Metrics](https://go.documentation.sas.com/doc/en/espcdc/default/espts/n00wh5gutil1aun1mmvcj980u804.htm#n0pnpdnnlf3ohin1e2611v8ked2g).

## Next Steps

- Use [Monitoring SAS Event Stream Processing on Kubernetes](https://github.com/sassoftware/iot-kubernetes-monitoring-esp) to automatically discover and scrape the endpoints of ESP pods with Prometheus. This enables a centralized collection of ESP runtime metrics in Kubernetes for monitoring and analysis.
- Use the [ESP_Metrics dashboard](https://github.com/sassoftware/iot-kubernetes-monitoring-esp/blob/main/monitoring/dashboards/templates/dashboard-pod-level.json.template) as a base for visualizing the collected metrics in Grafana. This provides project-specific monitoring views that are tailored to the metrics and monitoring requirements of your ESP deployment.

## Additional Resources

For more information, see [Understanding ESP Server Metrics](https://go.documentation.sas.com/doc/en/espcdc/default/espts/n00wh5gutil1aun1mmvcj980u804.htm).