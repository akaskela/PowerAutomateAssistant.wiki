# Overview
The plugins in the namespace Kaskela.PowerAutomateAssistant.TrueFieldChange are used to overcome two limitations with Power Automate:
1. On an Update step, if you have multiple trigger fields you don't know which one caused the update.
2. In the Common Data Service, in some cases a field will trigger an update even if the field doesn't change. This is typically where a record is saved through the SDK with retrieved values. This plugin will allow you to configure if those "ghost" updates should register as a change.

These plugins (one for create and one for update) allow you to solve both of these issues by configuring steps in the Plugin Registration Tool. 

## Process
At a high level, what you'll do is add a new text field to your entity and when a record is created/updated, the plugin fills that field with all your configured fields which changed with that update, like this:
> address1_line1,address1_city,name

Your flow should be configured to run on change of this text field, and in your flow you can get the specific fields by splitting the field to an array.

## Pre-requisites
You'll need:
* Install either the managed or unmanaged Kaskela.PowerAutomateAssistant solution.
* Download the XrmToolBox, and ensure it has the Plugin Registration tool. You may need to install it from the Tool Library.

## Configuration (Record Create)
If you want to set the field when a record is first created, you'll need to configure a plugin to run on Create.

In this example, we'll say you want to configure the Contact entity to run on create if there's a firstname or emailaddress1.

1. Create a new text field on the entity you are configuring. The length should be at least as long as all of your field names combined or the plugin will fail. The new field name in this example is "afk_FlowTriggerField".
2. Open the XrmToolBox, then the Plugin Registration tool.
3. Find the assembly "Kaskela.PowerAutomateAssistant" and expand the option.
4. Right click on the Plugin "Kaskela.PowerAutomateAssistant.TrueFieldChange.PreCreate" and select "Register New Step"
5. Specify the following values (if not specified, leave the default options):
* Message: Create
* Primary Entity: Contact
* Event Pipeline: Pre-operation
* Unsecured Configuration:
> {
>  "TextFieldName" : "afk_FlowTriggerField",
>  "IncludeFalseChanges" : "false",
>  "TriggerFields" : [
>   "firstname",
>   "emailaddress1"
>  ]
> }


* The TextFieldName is the text field where the plugin is saving the modified fields.<br/>
* IncludeFalseChanges is if "Ghost" updates should count as a change (unused in Create)<br/>
* TriggerFields is an array of the fields that should be evaluated.<br/>
6. Click Register New Step

## Configuration (Record Update)
If you want to set the field when a record is updated, you'll need to configure a plugin to run on Update. This is similar to Create but has a few additional steps.

We'll use the same example as Create: Contact record, firstname and emailaddress1

1. Create a new text field on the entity you are configuring. The length should be at least as long as all of your field names combined or the plugin will fail. The new field name in this example is "afk_FlowTriggerField".
2. Open the XrmToolBox, then the Plugin Registration tool.
3. Find the assembly "Kaskela.PowerAutomateAssistant" and expand the option.
4. Right click on the Plugin "Kaskela.PowerAutomateAssistant.TrueFieldChange.PreUpdate" and select "Register New Step"
5. Specify the following values (if not specified, leave the default options):
* Message: Update
* Primary Entity: Contact
* Filtering Attributes: Select all the fields you want to include (firstname, emailaddress1)
* Event Pipeline: Pre-operation
* Unsecured Configuration:
> {
>  "TextFieldName" : "afk_FlowTriggerField",
>  "IncludeFalseChanges" : "false",
>  "TriggerFields" : [
>   "firstname",
>   "emailaddress1"
>  ]
> }

* The TextFieldName is the text field where the plugin is saving the modified fields.<br/>
* IncludeFalseChanges is if "Ghost" updates should count as a change.<br/>
* TriggerFields is an array of the fields that should be evaluated.<br/>
6. Click Register New Step
7. Right-click on the newly created step and select "Register New Image" and set the following values:
Click on the checkbox "Pre Image"
Name: Entity (anything)
Entity Alias: Entity (anything)
Parameters: Select the attributes you are evaluating (firstname, emailaddress1)
8. Click Register Image

## Supported Fields
I've confirmed these field types work, setting from null to a value, a value to null, and value to a changed value. Also confirmed that the "ghost" updates work as configured in the Settings:
* Option Set
* Multi-Select Option Set
* Single Line of Text
* Multiple Lines of Text
* Lookup
* Customer
* Owner
* Boolean
* Date / DateTime
* Decimal
* Float
* Money
* Whole Number
* I have not tested the Regarding field but that should work based on the Lookup / Customer / Owner evaluations.

## Unsupported Fields
I have not tested these fields and would not expect them to work:
* Party List (To, CC, etc.)
* File
