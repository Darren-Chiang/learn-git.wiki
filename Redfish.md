## What is Redfish 
Redfish is a management standard using a data model representation inside of a hypermedia RESTful interface. The model is expressed in terms of standard, machine-readable Schema, with the payload of the messages being expressed in JSON. The protocol itself leverages OData v4. Since it is a hypermedia API, it is capable of representing a variety of implementations via a consistent interface. It has mechanisms for managing data center resources, handling events, long lived tasks and discovery as well.  

## Why REST, HTTP and JSON?
REST: The API architecture
* Rapidly replacing SOAP 
 
HTTPS: The Web protocol
* Well-understood by admins
* Known security model
* Known network configuration  

JSON: Modern data format
* Human-readable
* Simpler than XML
* Modern language support

## URIs
 
Redfish is a hypermedia API. That means that you get to all the resources through URLs returned from other resources.   
A URI is used to identify a resource, including the base service and all Redfish resources.
 
  * Example:   
        ` https://mgmt.vendor.com/redfish/v1/Systems/1 ` 
       * The first part is the scheme and authority portion (https:<span></span>//mgmt.vendor.com).
       * The second part is the root service and version (/redfish/v1/).
       * The third part is the unique resource path (Systems/1).

## Basic Concepts
The resource format is defined by a Schema. Each resource has a specific format that is specified in the Redfish Schema that the client can use to determine the semantics about the resource.

The Redfish Schema is defined in two formats: an OData-Schema format and a JSON Schema format. It is defined in the OData Schema format (CSDL) so that generic OData tools and applications can interpret it. It is defined in the JSON Schema format for other environments - like Python scripts, JavaScript code and visualization.  

Schema index : https://redfish.dmtf.org/redfish/schema_index


## Collections
  In Redfish, a collection represents a group of similar resources. Examples include **Systems**, **Managers** and **Chassis**.

  A System represents the logical view of a computer system. Any subsystem accessible from the host CPU is represented in a System resource. Each System instance will have CPUs, memory and other components. Computer systems are contained asmembers of the Systems collection.  

  The Managers collection contains BMCs, Enclosure Managers or any other component managing the infrastructure. Managers handle various management services and can also have their own
components (such as NICs).  

The Chassis collection contains resources that represent the physical aspects of the infrastructure. A single Chassis resource can house sensors, fans and the like. Racks, enclosures and blades are examples of Chassis resources included in the Chassis collection. Redfish also provides a method to represent a Chassis contained within another Chassis. 


## Common properties

https://redfish.dmtf.org/redfish/mockups/v1/866

  |Property             | Descrtpitons                                          |
  | ------------------- | ----------------------------------------------------- |
  | @odata.type         | which is used to find the schema that defines this resource |  
  | @odata.id           | which has the URL to this resource. This is an href, but since Redish is based on OData this property is called "@odata.id" and not "href" |
  | @odata.context      |The OData description of a payload                     |
  | @odata.etag         | The current ETag for the resource                     |
  |Members [ { <br> @odata.id <br> } ]| Contains the members of this collection. <br> A link to a resource instance which is a member of this collection |
  | Members<span></span>  @odata.count | which defines the number of resources in a collection |
  | Id                  |The Id property of a resource uniquely identifies the resource within the Resource Collection that contains it. The value of Id is unique within a Resource Collection             |
  | Name                | The Name property is used to convey a human-readable moniker for a resource. The value of Name is NOT necessarily unique across resource instances within a Resource Collection   |
  | Oem { }             | This is the manufacturer/provider specific extension moniker used to divide the Oem object into sections |

##  Frequently used properties  

  | Property      | Descrtpitons                                          |
  | --------------| ----------------------------------------------------- |
  | Actions { }   | This object contains definitions for the Redfish Actions available for this resource |  
  | Links { }     | The Links property represents the links associated with the resource, as defined by that resource's schema definition |
  

## Sessions
The URI for establishing as session is also allowed to be used for POST unsecured so that you may establish a session. This URI is `/redfish/v1/Sessions`





## Versioning
Redfish has two kinds of versioning - the version of the protocol and the version of the resource schema. The version of the protocol is in the URI - that's why you should start at /redfish/v1/. 

Each resource has a resource type definition. Resource types are defined in versioned namespaces. Each resource instance has the type represented using the OData type annotation "@odata.type". The value of the type annotation is the URI of the resource type, including the versioned namespace. So when you see "@odata.type" : "#ServiceRoot.1.0.0.ServiceRoot", you are dealing with a resource that adheres to the ServiceRoot type definition, defined in 1.0.0 version of the ServiceRoot schema. The corresponding schema file would be located at /schema /v1/ServiceRoot in the Redfish schema repository. So the full URI for the type would be "/schema /v1/ServiceRoot#ServiceRoot.1.0.0.ServiceRoot. The schema file may contain other types used by in the resource type definition (for example, structured types and enums), which would have the same resource path but the fragment would describe a different type definition, typically within the same namespace.


https://redfish.dmtf.org/redfish/mockups/v1/866  
https://www.dmtf.org/sites/default/files/standards/documents/DSP2046_2018.2_0.pdf  
https://www.dmtf.org/sites/default/files/standards/documents/DSP0266_1.5.0.pdf  
https://www.dmtf.org/sites/default/files/standards/documents/DSP2044_1.0.0.pdf
https://www.dmtf.org/sites/default/files/DSP2044%20Redfish%20%E7%99%BD%E7%9A%AE%E4%B9%A6%201.0.0.pdf



