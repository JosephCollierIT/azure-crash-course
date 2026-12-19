<h1>Microsoft Azure Crash Course: Creating and Managing Cloud Resources</h1>

<h2>Description</h2>
In this lab, I got hands-on with the Microsoft Azure Portal using an Azure for Students subscription. I navigated core cloud services, created a Resource Group and a Storage Account, uploaded a plain-text file to Azure Blob Storage, edited the file directly inside the portal, downloaded the updated file to verify the changes locally, deleted the Resource Group to clean up all resources, and checked Cost Management to confirm no unexpected charges were incurred.
<br />


<h2>Languages and Utilities Used</h2>

- <b>Microsoft Azure Portal</b>
- <b>Azure Resource Groups</b>
- <b>Azure Storage Accounts (Blob Storage)</b>
- <b>Azure Cost Management + Billing</b>

<h2>Environments Used</h2>

- <b>Microsoft Azure (Azure for Students)</b>
- <b>Web Browser</b>

<h2>Program walk-through:</h2>

<p align="center">
1.) I signed in to the Microsoft Azure Portal (<a href="https://portal.azure.com">portal.azure.com</a>) with my Azure for Students subscription and explored the home dashboard, including <b>Resource groups</b>, <b>Virtual machines</b>, <b>Subscriptions</b>, and <b>Cost Management</b>. <br/>
<img src="images/01-azure-portal-home.png" height="80%" width="80%" alt="Microsoft Azure Portal home dashboard"/>
<br />
<br />
2.) I created a new <b>Resource Group</b> (<code>rg-coursecareers-lab1</code>) under my Azure for Students subscription to keep all resources for this lab organized in one container so they can be deleted cleanly together. <br/>
<img src="images/02-resource-group-created.png" height="80%" width="80%" alt="Azure Resource Group overview page"/>
<br />
<br />
3.) Inside the Resource Group, I deployed a Standard <b>Storage Account</b> with <b>Locally-redundant storage (LRS)</b> in the <b>North Central US</b> region (matching the subscription's allowed deployment region policy) for Azure Blob Storage. <br/>
<img src="images/03-storage-account-created.png" height="80%" width="80%" alt="Azure Storage Account overview page"/>
<br />
<br />
4.) Under <b>Data storage -&gt; Containers</b>, I created a private blob container named <code>lab1-files</code>, created a plain-text file (<code>lab1-test.txt</code>) locally, and uploaded it into the container. <br/>
<img src="images/04-file-uploaded.png" height="80%" width="80%" alt="Plain-text file uploaded to Azure Blob Storage container"/>
<br />
<br />
5.) I opened <code>lab1-test.txt</code> inside the Azure Portal, switched to the <b>Edit</b> tab, added a new line directly in the cloud (<code>Edited directly inside the Azure Portal Storage Account.</code>), and saved the updated blob. <br/>
<img src="images/05-file-edited-in-portal.png" height="80%" width="80%" alt="Editing and saving lab1-test.txt directly inside the Azure Portal"/>
<br />
<br />
6.) I switched back to the blob's <b>Overview</b> tab, downloaded <code>lab1-test.txt</code> back to my local machine, and opened it locally to confirm the edited line from Azure was preserved (file size increased from 106 B to 163 B). <br/>
<img src="images/06-file-downloaded.png" height="80%" width="80%" alt="Downloading the edited blob file from Azure Storage"/>
<br />
<br />
7.) To follow cloud cost-hygiene best practices and avoid leaving unused resources running, I deleted the entire <b>Resource Group</b> (which automatically removed the Storage Account and container inside it) and refreshed the Resource groups view to verify it was completely gone. <br/>
<img src="images/07-resource-group-deleted.png" height="80%" width="80%" alt="Resource groups list confirming lab resource group was deleted"/>
<br />
<br />
8.) Finally, I opened <b>Cost Management -&gt; Cost analysis</b> to review spending for the billing period and verify that no unexpected charges were incurred. <br/>
<img src="images/08-cost-analysis.png" height="80%" width="80%" alt="Azure Cost Management Cost analysis page showing no cost reported"/>
</p>
