# What's new in the Azure Security Center GitHub community?

This page shows an overview about what automation artifacts have recently been added to the Azure Security Center GitHub. Please note that we only list **new artifacts**, no maintenance commits, in the table below.

## Acknowledgements

Thank you to all contributors for sharing your artifacts with the community!

## Latest additions

Please find the latest additions, ordered by date, in the table below.

| Artifact | Description | Author | Date |
| ------ | ------ | ------ | ------ |
| [Export-ComplianceData](https://github.com/Azure/Azure-Security-Center/tree/master/Workflow%20automation/Export-ComplianceData) | This _Logic App_ will pull compliance assessment results from all subscriptions and store it in an existing Log Analytics Workspace. | [Tom Janetscheck](https://github.com/TomJanetscheck) | 09/16/2020 |
| [Audit Key Vaults with non-expiring secrets](https://github.com/Azure/Azure-Security-Center/tree/master/Security%20Recommendations/Custom%20Policies/Audit%20Key%20Vaults%20with%20non-expiring%20secrets) (currently removed for maintenance changes)| This _Audit Policy_ will inform you about Key Vault secrects that do not have an expiry date. | [Lior Arviv](https://github.com/liorarviv) | 09/10/2020 |
| [Notify recommendations based on Azure Activity](https://github.com/Azure/Azure-Security-Center/tree/master/Workflow%20automation/Notify-ASCRecommendationsbyAzureActivity) | A _LogicApp Playbook_ which will inform people that have created or updated the respective Azure Resource within the last 7 days. Based on Azure Activity, one can assume that the person who has created or updated the resource is responsible for its security, too. | [Nathan Swift](https://github.com/swiftsolves-msft) | 08/27/2020 |
| [Block brute force attack](https://github.com/Azure/Azure-Security-Center/tree/master/Workflow%20automation/BlockBruteforceAttack) | A _LogicApp Playbook_ which will automatically block attacking IP addresses in a Network Security Group (NSG) rule and send an information email once a brute force attack is detected. | [Safeena Begum](https://github.com/safeenab786) | 08/26/2020 |
| [Send Secure Score Reduction Alert](https://github.com/Azure/Azure-Security-Center/tree/master/Secure%20Score/Secure%20Score%20Reduction%20Alerts) | A _LogicApp Playbook_ which will send you an alert email, once your Secure Score drops by a configurable percentage. | [Safeena Begum](https://github.com/safeenab786) | 07/31/2020 |
| [Send-WeeklyComplianceReport](https://github.com/Azure/Azure-Security-Center/tree/master/Workflow%20automation/Send-WeeklyComplianceReport) | A _LogicApp Playbook_ which will send you a weekly compliance status report for all your subscriptions per email. | [Tom Janetscheck](https://github.com/TomJanetscheck) | 07/14/2020 |
| [Azure Resource Graph - ASC Pricing](https://github.com/Azure/Azure-Security-Center/tree/master/ARG%20queries/Starter%20Kit%20-%20ASC%20Pricing) | _Azure Resource Graph (ARG) queries_ to determine the ASC pricing tier on all subscriptions | [Martina Lang](https://github.com/martinalang) | 07/10/2020 |
| [Secure Score Over Time Reports](https://github.com/Azure/Azure-Security-Center/tree/master/Secure%20Score/PowerBI-SecureScoreReport) | A _PowerBI dashboard_ madeup of the data which is gathered using the [Get-SecureScoreData](https://github.com/Azure/Azure-Security-Center/tree/master/Secure%20Score/Get-SecureScoreData) LogicApp. | [Amit Magen](https://github.com/amitmag-ms) | 07/08/2020 |
| [ASC Qualys Container Report](https://github.com/Azure/Azure-Security-Center/tree/master/Workbooks/ASCQualysDashboard) | An _Azure Monitor Workbook_ which provides a unified view on the information collected by the Qualys agent running as part of the integrated vulnerability scanner for VMs and Containers. | [Nathan Swift](https://github.com/swiftsolves-msft) | 07/02/2020 |
| [Export-ASCDataToEventHub](https://github.com/Azure/Azure-Security-Center/tree/master/Workflow%20automation/Export-ASCDataToEventHub) | A _LogicApp Playbook_ which will export Secure Score, Recommendations, and Assessment results from the Azure Security Center APIs to an Eventhub. | [Tom Janetscheck](https://github.com/TomJanetscheck) | 06/25/2020 |
| [Qualys VA Solution](https://github.com/Azure/Azure-Security-Center/tree/master/Remediation%20scripts/Enable%20the%20built-in%20vulnerability%20assessment%20solution%20on%20virtual%20machines%20(powered%20by%20Qualys)) | _PowerShell script_ and _Deploy if not exists (DINE) policy_ to enable the builtin Qualys VA solution at scale | [Lior Arviv](https://github.com/liorarviv) | 06/25/2020 |

If you also want to publish your automations in the Azure Security Center GitHub, please refer to the [Get Started](https://github.com/Azure/Azure-Security-Center/wiki#roll-up-em-sleeves-and-lets-get-started) section in this wiki.