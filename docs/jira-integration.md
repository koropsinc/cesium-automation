- [Jira Service Management](#jira-service-management)
- [Service Request Automation](#service-request-automation)
- [Jira Integration](#jira-integration)
  - [Prerequisites](#prerequisites)
  - [Installation on Jira Cloud Instance](#installation-on-jira-cloud-instance)
  - [Configuring the Cesium connection](#configuring-the-cesium-connection)
  - [Configuring Automation Rules in Jira](#configuring-automation-rules-in-jira)
  - [Using the Jira issue in a Cesium workflow](#using-the-jira-issue-in-a-cesium-workflow)
  - [Checking Workflow Run History](#checking-workflow-run-history)
  

# Jira Service Management
Most organizations today require a strong IT Team to help them harness the power of technology to power their business processes. Jira is one of the most popular IT Service Management tool used by IT teams to create a catalog of services they offer.
Read more about [ITSM and Jira here](https://www.atlassian.com/itsm/service-request-management).
At its core, Jira allows your business users to request services from your IT department in a smooth and systematic way and allows the organization to track on how well these services are being provided.

# Service Request Automation
A strong service request management practice can be streamlined with automation to deliver results to your customers faster.
Cesium Ops gives you the power to use your favorite technology like shell, Python, Docker etc to automate service requests and run the automation workflow in response to user requests in Jira.
You can use Cesium Ops to setup workflows and task executors in your infrastructure and then use our Jira integration to trigger the workflows on specific Jira events.

# Jira Integration
Cesium Automation's Jira integration is a Forge app. It pairs Jira JQL queries with Cesium workflows and runs a workflow when a matching issue is created or its status changes.

## Prerequisites
* A Jira Cloud site and permission to install apps. A Jira administrator must install and configure the integration.
* A Cesium tenant with a workflow and a task executor configured to run it.
* A Cesium tenant app. A Cesium tenant administrator can create one under **Settings → Tenant Apps**. Keep its app ID and secret private.

## Installation on Jira Cloud Instance
Ask your Cesium administrator for the Forge app installation link, then have a Jira administrator install **Cesium Automation** on your Jira Cloud site. After installation, the app is available under **Apps → Cesium Automation**. The app's administration settings are also available from Jira's app management screen.

## Configuring the Cesium connection

In Jira, open **Apps → Manage apps**, select **Cesium Automation**, then **Configure**. You can also use the app's **…** menu and choose **App settings**.

![Open Cesium Automation app settings in Jira](images/jira/jira-forge-manage-settings.png)

In Cesium, find the tenant reference ID in the `tenantRefId` field in your Tex configuration file. Combine it with the app ID and app secret using this format:

```text
<TENANT_REF_ID>:<APP_ID>:<APP_SECRET>
```

Paste this value into the Cesium bearer token field in Jira and select **Save token**. Enter the value without a `Bearer ` prefix; the app adds that prefix when it calls Cesium. The token is stored in Forge's encrypted Secret Store and is never shown again in the settings page. To change it, enter a replacement token and save it. Use **Remove token** to disconnect the site.

![Cesium bearer token settings in Jira](images/jira/jira-forge-save-token.png)

Treat this value like a password. Anyone who has the tenant ID, app ID, and app secret can make API requests as that app for the tenant.

## Configuring Automation Rules in Jira

Open **Apps → Cesium Automation**. Jira administrators can add, edit, and delete mappings on the **JQL to workflow mappings** page. For each mapping:

1. Enter a name to identify the rule.
2. Enter a JQL query that selects the Jira issues to handle. Use Jira's issue search to check that the query matches the intended issues.
3. Enter the Cesium workflow ID. Find the ID in the workflow details in Cesium.
4. Leave **Enable this mapping** checked to activate it, then select **Save mapping**.

![Create a JQL-to-workflow mapping in the Cesium Jira app](images/jira/jira-forge-create-jql-workflow-mapping.png)

Enabled mappings are checked when an issue is created and when its status changes. The workflow runs if the issue matches the mapping's JQL. Other issue updates and comment events do not trigger this integration. Jira event delivery is asynchronous and can take up to three minutes.

To test or manually run a saved mapping, enter a Jira issue key (for example, `ABC-42`) or issue ID next to that mapping and select **Run now**. The mapping must be enabled. Use **Edit** to change it or **Delete** to remove it.


## Using the Jira issue in a Cesium workflow

Configure the Cesium workflow to accept an input named exactly `JIRA_ISSUE`, then pass it to the task that needs the Jira issue key. Reference it in task arguments as `${inputs[JIRA_ISSUE]}`. Both automatic runs and **Run now** send this input as the Jira issue key or ID.

The integration does not send the full Jira webhook body. It sends `JIRA_ISSUE` and the description `Jira Integration`. 
Use the issue key with your Jira API or another integration if your workflow needs additional issue details.

## Checking Workflow Run History
If you want to see the runs of a workflow, navigate to the workflow details and click on "View History" button on the top right corner of the page.
The next page will show you each run of the workflow. Clicking on a run shows its details. Jira-triggered runs use the description `Jira Integration`; the `JIRA_ISSUE` input is included with the run parameters and is available for debugging.

![Workflow Run triggered by Jira Cesium Automation](images/jira/jira-forge-cesium-automation-triggered-wfrun.png)
