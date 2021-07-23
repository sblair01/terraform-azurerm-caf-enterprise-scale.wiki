## Overview

This page describes how to deploy Enterprise-scale management resources providing guidance on how to configure Log Analytics and Azure Security Center preferences. The following resources are deployed with this module:

* resource group
* log analytics workspace
* automation account
* linked service to the analytics automation account


### Enable and configure management resources (Level 200)
- Set and enable the `configure_management_resources`  variable
- Add parameters for enabling/disabling management resources
- Add parameters to set location and resource tags
- Create custom configurations for Log Analytics and ASC



> PREREQUISITE: Ensure the module version is set version  0.2.0 or greater
```hcl
     module "enterprise_scale" {
      source = "Azure/caf-enterprise-scale/azurerm"
      version = "0.4.0"

     }
```

If upgrading to a later version of this module, make sure to run `terraform init`

To initiate the resource creation,  `deploy_managagement_resources` must be set to true. The  `subscription_id_management` is a required variable so that the resources have somewhere to land. Enabling these two variables will deploy ~200 resources mostly consisting of Deploy if Not Exist policies and RBAC permissions.

## Example root module
This example will deploy resources for centrally managing the Enterprise Scale Landing Zone with default configurations that can be adjusted once you are up and going in the subscription specified:


```hcl
    data "azurerm_client_config" current {}

    module "enterprise_scale" {
      source = "Azure/caf-enterprise-scale/azurerm"

      version = "0.4.0"


    root_parent_id = data.azurerm_client_config.current.tenant_id
    root_id = "var.root_id" 
    root_name = "var.root_name"
    deploy_management_resources = "true" 
    subscription_id_management = var.subscription_id_management" //Required variable
    
    }

```
> NOTE: If deploying the module as part of code that deploys multiple subscriptions (e.g core landing zone - identity, connectivity), the subscription_id's should be set as their own local variables under separate providers. This is covered in the advanced examples found here: ./%5BExamples%5D-Multi-Subscription-Deployment.md 

The module allows for further configuration of log analytics and azure security center by setting the `configure_management_resources` variable.
This configuration requires three mandatory variables:
     location: where the resource group will be deployed
     advanced:  [tbd]
     tags: add any specific tag that the resources permit

For this configuration you must pass in both log analytics and security center. If you want to disable
either or both of these resources, set the enabled flag to *false*.

```hcl
    settings = {
      log_analytics = {
        enabled = false
     }
```
If you've already deployed management resources, this will allow you to enable or disable specific parameters.
Every parameter set to true will create new principal id's that will force replacement in place of the existing
roles and policies to reassign them to the log analytics and sentinel resources specified. Likewise, if set to false, existing configurations will be removed.  

If location is not specified, the resources will default to *eastus*
```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 2.66.0"
    }
  }
}

provider "azurerm" {
  features {}
}

    #Pull current Tenant ID from connection settings and store to data source
    
    data "azurerm_client_config" core {}

    module "enterprise_scale" {
      source = "Azure/caf-enterprise-scale/azurerm"
      version = "0.4.0"

    root_parent_id = data.azurerm_client_config.current.tenant_id
    root_id = "var.root_id" 
    root_name = "var.root_name"
    deploy_management_resources = "true"
    subscription_id_management = [] 
    configure_management_resources = {
        settings = {
      log_analytics = {
        enabled = true
        config = {
          retention_in_days                           = 30
          enable_monitoring_for_arc                   = true
          enable_monitoring_for_vm                    = true
          enable_monitoring_for_vmss                  = true
          enable_solution_for_agent_health_assessment = true
          enable_solution_for_anti_malware            = false
          enable_solution_for_azure_activity          = true
          enable_solution_for_change_tracking         = true
          enable_solution_for_service_map             = false
          enable_solution_for_sql_assessment          = true
          enable_solution_for_updates                 = true
          enable_solution_for_vm_insights             = true
          enable_sentinel                             = true
        }
      }
      security_center = {
        enabled = true
        config = {
          email_security_contact             = "email@replace_me.com"
          enable_defender_for_acr            = true
          enable_defender_for_app_services   = true
          enable_defender_for_arm            = true
          enable_defender_for_dns            = true
          enable_defender_for_key_vault      = true
          enable_defender_for_kubernetes     = false
          enable_defender_for_servers        = true
          enable_defender_for_sql_servers    = true
          enable_defender_for_sql_server_vms = true
          enable_defender_for_storage        = true
        }
      }
        }
    location = "eastus"
      advanced = null
      tags     = null
      }
    }
```
You should now have a deployment as seen below

![Deploy-Default-Configuration](./media/examples-deploy-management-resources.png)

IMPORTANT: Log Analytics and Security Center policies must enabled in order to deploy

If you are using an `archetype_exclusion_root.json` in your code, make sure to  not disable Log Analytics or Security Center policies when using this module. ASC and Log Analytics will fail to deploy if the required policies are not in place. Here is an example of an exclusion that will not deploy Log Analytics or Security Center:

```json
{
  "exclude_es_root": {
    "policy_assignments": [
      "Deploy-ASC-Monitoring",
      "Deploy-ASC-Defender",
      "Deploy-Log-Analytics"
    ],
    "policy_definitions": [],
    "policy_set_definitions": [],
    "role_definitions": [],
    "archetype_config": {
      "parameters": {},
      "access_control": {}
    }
  }
}
```

The module will see that it's not allowed to assign the required policies and will **not** create the resources. This follows the Enterprise Scale principle of governance by default ensuring that deploy if not exist create the resources and their required dependencies automatically.
