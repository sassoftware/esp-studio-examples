# Power AI Agents with Real-time Analytics & Model Context Protocol
## Overview

SAS Event Stream Processing (ESP) processes streaming data in real time. With Model Context Protocol (MCP), business users and analysts can ask an artificial intelligence (AI) agent for live operational insights. This is done in natural language without needing to understand the underlying event streams, data model, or project logic. Because the agent works through SAS Event Stream Processing, its answers are grounded in trusted, up-to-date data and AI. This reduces hallucinations and outdated answers. Projects are governed and versioned, and the results that they return are usually deterministic.

MCP closes the gap between language models and live operational systems by enabling a project to expose its project logic and operations as structured, discoverable capabilities. SAS Event Stream Processing MCP enables an MCP client to combine the following elements:

- real-time streaming analytics that reflect what is happening
- project logic and AI models that already exist in ESP without rebuilding them for generative AI use
- tools that are exposed in a consistent, discoverable way and described in business terms
- a set of actions where the MCP client invokes only what the project explicitly exposes

The value of MCP in SAS Event Stream Processing is that it enables AI systems to work with live data pipelines and decision logic, rather than substituting a generic chat interface for a real-time analytics engine.

This example uses [Processing Data from Sailing Boats](../sailing/README.md) to demonstrate the pattern in a practical way. It shows how a boat telemetry stream can be translated into MCP tools that an LLM uses to answer questions or perform actions within the project.
## Use Case

This project identifies two geographic areas of interest: a dockyard exclusion zone where boats are not permitted to enter and a marina where a speed restriction is applied.

The project reads boat telemetry from CSV files and processes it through a sequence of windows that do the following:

- ingests boat positions
- unifies and enriches events
- evaluates whether a boat is inside the exclusion zone
- detects speeding events
- retains recent state and aggregates important outcomes

The MCP layer adds an AI-friendly interface on top of the project. It exposes reusable operations for an MCP client such as Claude, ChatGPT, VS Code, or SAS Retrieval Agent Manager.

The project contains several preconfigured MCP tools:

- PublishAreaOfInterest: publishes a new area-of-interest event into the `Areas_Of_Interest` stream
- QueryExclusionZoneViolations: queries recent exclusion-zone data from the relevant window
- ObtainSpeedingEvents: filters retained boat data using area name and speed threshold and returns the results
- CheckBoatInExclusionZone: submits a boat position to a scoring flow and returns whether that point is inside the exclusion zone

The project also includes Python snippet logic for these operations.

## Source Data

- The `model.xml` file contains the project definition, including the configured MCP tools.
- The `boat1.csv`, `boat2.csv`, `boat3.csv`, `boat4.csv` files contain boat telemetry input streams.
- The `geoArea.csv` file contains input data in the form of geographic areas-of-interest.

## MCP Concepts in ESP Studio

At a high level, ESP supports three MCP components:

- Tools: actions that the MCP client calls to perform work in the project
- Prompts: predefined instructions or task templates for common user tasks
- Apps: reusable user interfaces or task flows surfaced to the MCP client

In this example, the primary focus is on tools. However, the same project can be used as a foundation for prompts and apps in real deployments.

The key idea is that an LLM does not need to know how to operate the project directly. It only needs to know which MCP tools are available, what they do, and what inputs to expect. By adding semantic descriptions of the operational context, people can ask questions the way they think. For example, "Which boats are speeding?" instead of "Which events are in my_window?"

### Adding MCP Tools and Apps in SAS ESP Studio

In SAS Event Stream Processing Studio, the process of creating a project that uses MCP is as follows:

1. Design the project and define its windows and logic
2. Configure one or more MCP tools to expose the project actions
3. (Optional) Define MCP apps and prompts for common use cases
4. Run the project so that the server's MCP endpoint is exposed
5. Connect an MCP client to the endpoint

MCP tools, apps, and prompts are visible and configurable in the **Model Context Protocol** section of the **Project** pane:
![ESP Studio MCP tools](img/MCP_Tools_List.png "ESP Studio MCP tools")

Configure the MCP tool in the **Add Model Context Protocol Tool** window. Here, you can specify the name, description, type, and other aspects of the tool:
![Configuration of an MCP tool](img/MCP_Tool_Configuration.png "Configuration of an MCP tool")


## Exposure of the MCP Endpoint

When the project is running, the ESP server exposes an MCP endpoint at `/eventStreamProcessing/v2/mcp`.

The exact URL depends on how and where the project is deployed. In a local developer setup, it can be a local machine endpoint. For example, in an ESP Project Container, it could look like this:

`http://localhost:31415/eventStreamProcessing/v2/mcp`

In a Kubernetes deployment, it could be a cluster-exposed endpoint behind the SAS Event Stream Processing service route or an ingress path. In a production deployment, the full address typically looks like this:

`https://<host>/SASEventStreamProcessingServer/<server-prefix>/eventStreamProcessing/v2/mcp`

The server prefix can be found depending on how the project is started. For projects started in **test mode**, the host value of the project is in the **ESP Servers** tab.  For projects started in SAS Event Stream Manager, the Source value is found in the expanded project when viewing the ESP server. For example, `https://<host>/SASEventStreamProcessingServer/sailing_with_mcp/eventStreamProcessing/v2/mcp`.

## Deployment Strategies

The same project can be exposed through different deployment patterns. The main distinction is whether the project is running on a local machine or in a Kubernetes-based environment.

### Option 1: ESP Project Container

This is the simplest way to test MCP with a local MCP client such as VS Code. An ESP Project Container built around this MCP example project must be available. For more information, see [SAS Help Center: Creating Project Containers](https://helpcenter.unx.sas.com/test/doc/en/espcdc/v_078/esmuse/p1lpbl7fvj9ivln1mjixi4hdrnu7.htm).

Set-up steps:

1. Start the ESP Project Container containing the MCP example project from the command line. As part of the `start` command, the 31415 port should be published to the host machine. Here is an example:
   ```
   docker run \
     -p 31415:31415 \
     -e ESPENV_LICENSE="$ESPENV_LICENSE" \
     -h localhost \
     --env=SAS_ESP_SERVER_BASE_URL=http://localhost:31415 \
     <your-project-container-image>
   ```
    - The ESP Project Container exposes the MCP endpoint at a local URL (for example, `http://localhost:31415/eventStreamProcessing/v2/mcp`).
2. Point your MCP-capable client to the local MCP endpoint, according to the MCP client's documentation. The MCP client must be able to reach local URLs.

This setup works well for local development because there is no port forwarding requirement, and the client and server are on the same machine or the same secure local network.

The ESP Project Container can also be used in SAS Retrieval Agent Manager as part of a container tool template. 

Set-up steps:

1. Create a new MCP tool server template. For more information, see [MCP tool server template](https://go.documentation.sas.com/doc/en/ragntmgrcdc/default/ragntmgrug/n1m15lao9qdiovn1de7ahvf2qzaj.htm).
2. In the **Transport** field, enter the URL related to the ESP Project Container.
3. In the **Port** field, enter 31415.
4. In the **Base Path** field, set the path to `eventStreamProcessing/v2/mcp`.
5. Select the **Files** tab. Add your ESP JWT license file in the **Configuration** tab:
   ![Adding the ESP JWT license file](img/RAM_License_File.png "Adding the ESP JWT license file")
6. Select the **Environment Variables** tab. Set the `ESPENV_LICENSE` environment variable to the path of the license file:
   ![Setting the ESPENV_LICENSE environment variable](img/RAM_ESPENV_LICENSE.png "Setting the ESPENV_LICENSE environment variable")

### Option 2: Kubernetes Deployment Using SAS ESP Studio or SAS Event Stream Manager

For a Kubernetes deployment, the project typically runs in SAS Event Stream Processing in a cluster or a project container environment. ESP Studio Test mode is a useful method of running the project for testing purposes; persistent deployment suitable for production can be achieved through SAS Event Stream Manager (ESM) or other deployment methods.

Set-up steps:

1. Open SAS Event Stream Processing Studio and import or install the example project.
2. Use ESP Studio or Event Stream Manager to run the project.
3. Confirm the ESP server's route is available in the cluster's internal or external network using the following steps:
   - For an MCP client to access the ESP server, the ESP server must be exposed through the cluster's external HTTP routing. Configure the cluster's ingress or equivalent routing mechanism to route requests from the external cluster host name to the Kubernetes Service for the ESP server.
   - Identify the service name for the running project. In Kubernetes deployments, this is derived from the project name and might be encoded. The service or host name can be obtained from ESP Studio or Event Stream Manager.
   - Use this service name to construct the external MCP endpoint: `https://<host>/SASEventStreamProcessingServer/<service-name>/eventStreamProcessing/v2/mcp`
   - Verify that this URL is reachable from outside the Kubernetes cluster before configuring the MCP client. A production deployment should use this externally routed endpoint rather than Kubernetes port forwarding.
4. Connect the MCP client to the MCP server endpoint.

This deployment model is useful when the project needs to be accessed by multiple clients.

**NOTE:** If the cluster is protected by Secure Sockets Layer (SSL), the MCP client must be able to trust the cluster's certificate authority or have the appropriate CA certificates installed.

## Connecting Clients to the MCP Endpoint

The process to connect to the MCP endpoint differs depending on the nature of the deployment and the chosen MCP client.

### Public Remote MCP
Claude Desktop, ChatGPT, and other common MCP clients can connect to the MCP endpoint if it is exposed to the public internet and available over HTTPS with a publicly trusted certificate. ESP authentication is still required. It is provided by an automated OAuth2 flow that is supported by major MCP clients.

Details of how to configure the MCP client to connect to the MCP server are provided by the client vendor:
- For ChatGPT, see [OpenAI: Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).
- For Claude Desktop, see [Claude Support: Get started with custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### Private Remote MCP and Locally Hosted MCP
The MCP endpoint is not always publicly accessible. This can occur in the following scenarios
- the environment where the project is running is in a private network or behind a firewall
- the environment is protected with a self-signed certificate or a private CA
- the project is running as a project container or on a local machine

MCP clients such as Claude Desktop and ChatGPT are unable to reach the MCP endpoint in these instances because MCP calls made by the clients are routed through the vendor's cloud infrastructure. Both vendors offer solutions for connecting to a private or locally-hosted remote MCP server:
- For ChatGPT, OpenAI offers a Secure MCP Tunnel solution that enables ChatGPT and other OpenAI products to communicate with the MCP server through your local machine. For more information, see [OpenAI Developers: Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels).
- Anthropic does not currently provide an official solution for Claude Desktop. Third-party solutions that aim to proxy remote MCP calls as local stdio for Claude Desktop are available, but these are not officially supported by Anthropic. For more information, see [GitHub: MCP Bridge](https://github.com/skroutz/mcp-bridge).

### SAS Retrieval Agent Manager (RAM)

SAS Retrieval Agent Manager is designed for orchestrated, workflow-style agent use cases that combine retrieval and tool execution.

Set-up steps:

1. Ensure that the ESP server has the `SAS_ESP_SERVER_BASE_URL` environment variable set to the correct base URL for the ESP server.
2. In SAS Retrieval Agent Manager, select **MCP Tools** from the navigation bar. 
3. Click *INSERT NEW ICON*.
4. Under the filter templates, select **Remote MCP Server**.
5. Click **Next**.
6. In the **Transport** field, enter HTTP.
7. In the **URL** field, enter the URL to the ESP server's MCP endpoint (for example, `https://<host>/SASEventStreamProcessingServer/<server-prefix>/eventStreamProcessing/v2/mcp`).
8. Click **Next**.
9. Provide any required authentication details in the **Authentication** tab, if applicable.
 - SAS Retrieval Agent Manager does not support automatic OAuth client discovery and registration for MCP connections. You must manually configure the OAuth client credentials and grant type.
8. Click **Finish**. Let SAS Retrieval Agent Manager discover the tools exposed by the ESP project.

For more information about configuring MCP servers in SAS Retrieval Agent Manager, see [SAS Retrieval Agent Manager: Adding an MCP Tool Server](https://helpcenter.unx.sas.com/test/doc/en/ragntmgrcdc/v_014/ragntmgrug/n05qjlu6s349yhn1sfa0nbvo31ad.htm).

### VS Code

Remote MCP connections can be configured in VS Code and made available to the integrated GitHub Copilot chat feature. MCP calls originate directly from the VS Code environment, allowing any reachable MCP server to be used even if it is not publicly accessible.

Set-up steps:

1. In VS Code, open the Copilot chat pane, and click the "Open Customizations" button. Alternatively, run **Chat: Open Customizations** from the command palette.
2. In the Customizations window, navigate to the **MCP Servers** section.
3. In the user group, click **Add Server**.
4. Select **HTTP (HTTP or Server-Sent Events)** and enter the MCP server endpoint.
5. In the name field, enter a name for the MCP connection.
6. Click **Global**.
7. Click **Copilot Global**.

## Testing the Connection

The easiest way to validate the MCP endpoint before connecting an LLM client is to use the MCP Inspector.

The Model Context Protocol documentation provides a useful [inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector) for testing server connections and tool exposure.

The inspector enables you to validate the following:

- the endpoint is reachable
- the server exposes the expected tools
- the input and output schema are correct
- and the MCP client calls the tools successfully

The inspector also supports apps and tools in current MCP implementations, so it is a practical validation utility for both.

## Additional Resources

- [SAS Event Stream Processing Studio Examples](https://github.com/sassoftware/esp-studio-examples)
- [Model Context Protocol Documentation](https://modelcontextprotocol.io/)
- [MCP Inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector)
- [SAS Event Stream Processing documentation](https://documentation.sas.com/doc/en/espcdc/default/espwlcm/titlepage.htm?fromDefault=)
- [Processing Data from Sailing Boats](../sailing/README.md)