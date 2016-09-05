# Overview

The cfboom-adminAPI module is a simple uniform service to interact with ColdFusion's Admin API. Current functionality centers around datasources. Future features depend on community feedback.

Some convenience methods are:

* `getDatasources()` : Returns a struct of registered datasources
* `getDatasource(required string name)` : Returns the named datasource
* `verifyDsn(required string name)` : Verifies the named datasource

## Installation Instructions

Just drop into your **modules** folder

## WireBox Mappings
The module registers the AdminService: `AdminService@cfboomAdminApi` that you can use to interface with ColdFusion's Admin API. Check out the API Docs for all the possible functions.

## Settings
You must set the admin password in your `ColdBox.cfc` file under a `cfboomAdminApi` struct:


```js
cfboomAdminApi = {
    // ColdFusion Admin password
    adminPassword = "Password123"
};
```

## Datasource Methods

Once you have an instance of the Administrator, you can call these methods:

* `public struct function getDatasources()` : Returns a struct of registered datasources
* `public struct function getDatasource(required string name)` : Returns the named datasource
* `public any function verifyDsn(required string name)` : Verifies the named datasource


```
#getInstance( "AdminService@cfboomAdminApi" ).getAdministrator().getDatasources()#
#getInstance( "AdminService@cfboomAdminApi" ).getAdministrator().getDatasource( "foo" )#
#getInstance( "AdminService@cfboomAdminApi" ).getAdministrator().verifyDsn( "foo" )#
```
