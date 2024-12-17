## AWS

### Adding users to account

Performing these actions requires membership of [serratus-admin](https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/groups/details/serratus-admin).

Create [new user on IAM page](https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/users).
- Prefix new user name by `rnalab`
- Provide user access to AWS management console, keep track of auto-generated credential file
- Add user to [serratus-devs](https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/groups/details/serratus-devs) group

Create [console access keys on IAM page](https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/users/details/maasslab-jordan?section=security_credentials)


### Modifying user permissions

Follow IAM best practices for minimal scope when creating roles and groups.

### Billing and cost management

Review [available reports](https://us-east-1.console.aws.amazon.com/costmanagement/home?region=us-east-1#/reports/overview)

Add email to [cost anomaly notifications](https://us-east-1.console.aws.amazon.com/costmanagement/home?region=us-east-1#/anomaly-detection/overview?activeTab=subscriptions)

Add email to [budget notifications](https://us-east-1.console.aws.amazon.com/billing/home?region=us-east-1#/budgets/details?name=Last%20month%20auto%20budget) 

### Important reminders

[Pathoplexus](https://pathoplexus.org/) is using resources (mainly RDS and kubernetes) in the `eu-central-1` region.

Serratus resources are generally under us-east-1.


--- 

## Azure

### Adding users to account

Performing these actions requires membership in group [169A_MOGEN_LOGAN-00_Admin](https://portal.azure.com/#view/Microsoft_AAD_IAM/GroupDetailsMenuBlade/~/Members/groupId/f5a43fa1-dcf8-4a91-baf3-f2cb4e31a12d)

Add user to group [169A_MOGEN_LOGAN-01_LoganDev](https://portal.azure.com/#view/Microsoft_AAD_IAM/GroupDetailsMenuBlade/~/Members/groupId/2d33e47b-781d-49b5-a183-e5aaaf789f58) 

Optionally, enforce MFA auth (including all access to outlook account, even if unrelated to Azure) [169A_MOGEN_LOGAN-External-ForceMFA](https://portal.azure.com/#view/Microsoft_AAD_IAM/GroupDetailsMenuBlade/~/Members/groupId/d14c895c-a8e0-4601-ae84-002abf9cdac4/menuId/)

### Modifying user permissions

This `169A_MOGEN_LOGAN-01_LoganDev` group is associated to role [169A_WHITELIST_SERVICES](https://portal.azure.com/#view/Microsoft_Azure_AD/AddRoleAssignmentsLandingBlade/scope/%2Fsubscriptions%2F16baf431-7010-4eff-afb2-b0dd95f914c3/priorityRoles~/%5B%5D), which provides full access to non-administrative services that are eligible for 169A subscription vouchers.


New roles can be [created here](https://portal.azure.com/#view/Microsoft_Azure_AD/CreateCustomRoleLandingBlade/roleId~/null/scope/%2Fsubscriptions%2F16baf431-7010-4eff-afb2-b0dd95f914c3/cloneRoleFlag~/false/createRoleFlag~/true/priorityRoles~/%5B%5D)

Roles can then be [assigned to groups here](https://portal.azure.com/#view/Microsoft_Azure_AD/AddRoleAssignmentsLandingBlade/scope/%2Fsubscriptions%2F16baf431-7010-4eff-afb2-b0dd95f914c3/priorityRoles~/%5B%5D)

Users can be [assigned to groups here](https://portal.azure.com/#view/Microsoft_AAD_IAM/GroupsManagementMenuBlade)


### Billing and cost management

Billing and cost review page [can be found here](https://portal.azure.com/#view/Microsoft_Azure_CostManagement/Menu/~/costanalysis/open/costanalysisv3/openedBy/AzurePortal)

Note: Azure OpenAI costs are in [a separate dashboard](https://portal.azure.com/#@utoronto.onmicrosoft.com/resource/subscriptions/16baf431-7010-4eff-afb2-b0dd95f914c3/resourceGroups/openai-resources/providers/Microsoft.CognitiveServices/accounts/openai-logan/billing)

Cost anomaly alerts [can be found here](https://portal.azure.com/#view/Microsoft_Azure_CostManagement/AlertRules.ReactView/open/AlertRules/openedBy/ACM.Menu.Alerts.AlertRules/flights~/%5B%222eaj9714%22%2C%223ec63167%22%2C%2240c1d860%22%2C%22520i1875%22%2C%225f1gd765_t%22%2C%225h91j176%22%2C%226844h369%22%2C%226hi63132%22%2C%227299h214%22%2C%227h454342%22%2C%228hh92531%22%2C%22addtags%22%2C%22aks_nestedtable%22%2C%22aksoverviewreact%22%2C%22allowcopilotpaneresize%22%2C%22argbrowsevmmaintenancebuttonsvmss_t%22%2C%22argtagsuggestionstrue%22%2C%22blockuntrusteddomains%22%2C%22browseroute-treatment%22%2C%22c2ha7242%22%2C%22cav3default%22%2C%22cd2g5759%22%2C%22connectionflight%22%2C%22controlplanevalidator%22%2C%22copilotactionable_all_t%22%2C%22copilotclienthistoryenabled%22%2C%22copilotdirectline1_treatment%22%2C%22copilotdirectlinetokennameobjectid_t%22%2C%22copilotextension_on%22%2C%22copilotmanageability2_t%22%2C%22copilotmanageabilityuimenu_t%22%2C%22copilotnexttosearch%22%2C%22creapistableprop_treatment%22%2C%22crossclouddeprecationbanner%22%2C%22cuid%22%2C%22customizekpi%22%2C%22dapr-resiliencey%22%2C%22dashboardsaveexperience%22%2C%22dedicatedflight%22%2C%22defaultservices-azureai%22%2C%22deploymentflight%22%2C%22deprecateconnectors%22%2C%22dh5c4807%22%2C%22dhh8i853%22%2C%22drilldown%22%2C%22eaapenableparquet%22%2C%22eaapmodernux%22%2C%22eb0bh918%22%2C%22eg99h362%22%2C%22enableautomationapismenutoc_on%22%2C%22enablecommandhandlerfromcopilotextension%22%2C%22enablecostmanagementparametertrue%22%2C%22enablemsgraphpasswordsynctreatment%22%2C%22enableregistrationpolicytrue%22%2C%22enableresiliency%22%2C%22entrasuitetrialtreatment%22%2C%22eudbhubaat%22%2C%22exportsv2%22%2C%22fa43g857%22%2C%22favoritesinmenu%22%2C%22fixedforwardcopilotfxtofx_on%22%2C%22fluentaienabled%22%2C%22fluentprewarmstrategy-extended%22%2C%22g9eja576%22%2C%22gh4fb325%22%2C%22h6i75724%22%2C%22handlersforprod0703%22%2C%22hcon%22%2C%22hubsaatrt%22%2C%22hubstenantaactrl%22%2C%22ie837816%22%2C%22ihgfa987%22%2C%22iso8601daterange%22%2C%22j1i2i921%22%2C%22jii3h243%22%2C%22jj920577%22%2C%22justreasonloggingenabled%22%2C%22learndocsenabled%22%2C%22linux-show-webjobs%22%2C%22mfanotificationflagsenabled%22%2C%22mgadvancedfilter%22%2C%22msaljs_true%22%2C%22msaljstokenexpvalidation_true%22%2C%22newalerts%22%2C%22newcontainerappenv%22%2C%22norwayeastaustraliaeastwestusgpt4o%22%2C%22oidc-deployment%22%2C%22oidcdefault%22%2C%22partnersolutionscontrol%22%2C%22preloadreactmodules%22%2C%22previewfeaturesreactviewtrue%22%2C%22productscolumn%22%2C%22reactbrowse-rg-disabled%22%2C%22reactinsights_treatment%22%2C%22reactplusnewbladetreatment%22%2C%22reactview%22%2C%22recommendationinsights%22%2C%22removebootparam_t%22%2C%22resourcetilecommandson%22%2C%22rgpolicyapi_fx%22%2C%22searchshowemail_treatment%22%2C%22shareddeletes%22%2C%22shellreact-treatment%22%2C%22showacaenvworkloadprofilesgpu%22%2C%22showbuildenvvariables%22%2C%22showtourguide-on%22%2C%22tablazyloading_treatment%22%2C%22troubleshootreactview_treatment%22%2C%22troubleshootv2%22%2C%22unifiedcopilot1enabled%22%2C%22useresourcetypebladereference%22%2C%22vmbrowsekindlvlcmdexecutionenabled%22%2C%22windows-container-show-webjobs%22%2C%22workloadtextflight%22%5D/scope~/%7B%22access%22%3A1%2C%22channel%22%3A3%2C%22entityObject%22%3A%7B%22id%22%3A%22%2Fsubscriptions%2F16baf431-7010-4eff-afb2-b0dd95f914c3%22%2C%22authorizationSource%22%3A%22Legacy%22%2C%22managedByTenants%22%3A%5B%5D%2C%22tags%22%3A%7B%22project%22%3A%22Logan%22%7D%2C%22subscriptionId%22%3A%2216baf431-7010-4eff-afb2-b0dd95f914c3%22%2C%22tenantId%22%3A%2278aac226-2f03-4b4d-9037-b46d56c55210%22%2C%22displayName%22%3A%22P169_MOGEN_LOGAN%22%2C%22state%22%3A%22Enabled%22%2C%22subscriptionPolicies%22%3A%7B%22locationPlacementId%22%3A%22Public_2014-09-01%22%2C%22quotaId%22%3A%22EnterpriseAgreement_2014-09-01%22%2C%22spendingLimit%22%3A%22Off%22%7D%2C%22properties%22%3A%7B%7D%7D%2C%22icon%22%3A%22Scopes%2FSubscription%22%2C%22id%22%3A%22%2Fsubscriptions%2F16baf431-7010-4eff-afb2-b0dd95f914c3%22%2C%22isActive%22%3Atrue%2C%22isSupported%22%3Atrue%2C%22name%22%3A%22P169_MOGEN_LOGAN%22%2C%22parent%22%3Afalse%2C%22status%22%3A%22enabled%22%2C%22subChannel%22%3A0%2C%22type%22%3A8%2C%22usesAnniversaryDates%22%3Afalse%7D/viewId~/null/list~/true/viewDisplayName~/null/viewDateRange~/null/enableAnomalyAlert~/true)

Subscription account [can be found here](https://portal.azure.com/#@utoronto.onmicrosoft.com/resource/subscriptions/16baf431-7010-4eff-afb2-b0dd95f914c3/overview)


### OpenAI

Our OpenAI resources are under the [`openai-logan`](https://portal.azure.com/#@utoronto.onmicrosoft.com/resource/subscriptions/16baf431-7010-4eff-afb2-b0dd95f914c3/resourceGroups/openai-resources/providers/Microsoft.CognitiveServices/accounts/openai-logan) resource group.

To get access to a model, retrieve the access token and endpoint from an existing or new [model deployment](https://ai.azure.com/resource/deployments?wsid=/subscriptions/16baf431-7010-4eff-afb2-b0dd95f914c3/resourceGroups/openai-resources/providers/Microsoft.CognitiveServices/accounts/openai-logan&tid=78aac226-2f03-4b4d-9037-b46d56c55210).


