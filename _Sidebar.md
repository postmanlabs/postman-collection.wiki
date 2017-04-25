## Classes

<dl>
<dt><a href="#CertificateList">CertificateList</a> ⇐ <code><a href="#PropertyList">PropertyList</a></code></dt>
<dd></dd>
<dt><a href="#Certificate">Certificate</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#Collection">Collection</a> ⇐ <code><a href="#ItemGroup">ItemGroup</a></code></dt>
<dd></dd>
<dt><a href="#Cookie">Cookie</a> ⇐ <code><a href="#new_PropertyBase_new">PropertyBase</a></code></dt>
<dd></dd>
<dt><a href="#Description">Description</a></dt>
<dd></dd>
<dt><a href="#EventList">EventList</a> ⇐ <code><a href="#PropertyList">PropertyList</a></code></dt>
<dd></dd>
<dt><a href="#Event">Event</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#FormParam">FormParam</a></dt>
<dd></dd>
<dt><a href="#HeaderList">HeaderList</a> ⇐ <code><a href="#PropertyList">PropertyList</a></code></dt>
<dd></dd>
<dt><a href="#Header">Header</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#ItemGroup">ItemGroup</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#Item">Item</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#PropertyList">PropertyList</a></dt>
<dd></dd>
<dt><a href="#Property">Property</a> ⇐ <code><a href="#new_PropertyBase_new">PropertyBase</a></code></dt>
<dd></dd>
<dt><a href="#ProxyConfigList">ProxyConfigList</a> ⇐ <code><a href="#PropertyList">PropertyList</a></code></dt>
<dd></dd>
<dt><a href="#ProxyConfig">ProxyConfig</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#QueryParam">QueryParam</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#RequestAuthBase">RequestAuthBase</a> ⇐ <code><a href="#new_PropertyBase_new">PropertyBase</a></code></dt>
<dd></dd>
<dt><a href="#RequestAuth">RequestAuth</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#RequestBody">RequestBody</a> ⇐ <code><a href="#new_PropertyBase_new">PropertyBase</a></code></dt>
<dd></dd>
<dt><a href="#Request">Request</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#Response">Response</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#Script">Script</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#Url">Url</a> ⇐ <code><a href="#new_PropertyBase_new">PropertyBase</a></code></dt>
<dd></dd>
<dt><a href="#VariableList">VariableList</a> ⇐ <code><a href="#PropertyList">PropertyList</a></code></dt>
<dd></dd>
<dt><a href="#VariableScope">VariableScope</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#Variable">Variable</a> ⇐ <code><a href="#Property">Property</a></code></dt>
<dd></dd>
<dt><a href="#Version">Version</a> ⇐ <code><a href="#new_PropertyBase_new">PropertyBase</a></code></dt>
<dd></dd>
</dl>

<a name="CertificateList"></a>

## CertificateList ⇐ <code>[PropertyList](#PropertyList)</code>
**Kind**: global class  
**Extends:** <code>[PropertyList](#PropertyList)</code>  

* [CertificateList](#CertificateList) ⇐ <code>[PropertyList](#PropertyList)</code>
    * [new CertificateList(list)](#new_CertificateList_new)
    * _instance_
        * [.resolveOne(url)](#CertificateList+resolveOne) ⇒ <code>[definition](#Certificate..definition)</code>
        * [.insert(item, [before])](#PropertyList+insert)
        * [.insertAfter(item, [after])](#PropertyList+insertAfter)
        * [.append(item)](#PropertyList+append)
        * [.prepend(item)](#PropertyList+prepend)
        * [.add(item)](#PropertyList+add)
        * [.remove(predicate, context)](#PropertyList+remove)
        * [.clear()](#PropertyList+clear)
        * [.populate(items)](#PropertyList+populate)
        * [.repopulate(items)](#PropertyList+repopulate)
        * [.all()](#PropertyList+all) ⇒ <code>Object</code>
        * [.one(id)](#PropertyList+one) ⇒ <code>PropertyList.Type</code>
        * [.get(key)](#PropertyList+get) ⇒ <code>PropertyList.Type</code>
        * [.each()](#PropertyList+each)
        * [.filter(rule)](#PropertyList+filter)
        * [.find(rule, [context])](#PropertyList+find) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
        * [.map(iterator, context)](#PropertyList+map)
        * [.count()](#PropertyList+count) ⇒ <code>Number</code>
        * [.idx(index)](#PropertyList+idx) ⇒ <code>PropertyList.Type</code>
        * [.indexOf(item)](#PropertyList+indexOf) ⇒ <code>Number</code>
        * [.has(item)](#PropertyList+has) ⇒ <code>Boolean</code>
        * [.eachParent(iterator, [context])](#PropertyList+eachParent)
        * [.toObject()](#PropertyList+toObject) ⇒ <code>Object</code>
        * [.toString()](#PropertyList+toString) ⇒ <code>String</code>
    * _static_
        * [.isCertificateList(obj)](#CertificateList.isCertificateList) ⇒ <code>Boolean</code>

<a name="new_CertificateList_new"></a>

### new CertificateList(list)

| Param | Type | Description |
| --- | --- | --- |
| list | <code>Array</code> | The list of certificate representations |

**Example** *(Create a new CertificateList)*  
```js
var certificateList = new CertificateList({}, [
       {
           name: 'my certificate for example.com',
           matches: ['https://example.com/*'],
           key: { src: '/path/to/key/file' },
           cert: { src: '/path/to/certificate/file' }
       },
       {
           name: 'my certificate for example2.com',
           matches: ['https://example2.com/*'],
           key: { src: '/path/to/key/file' },
           cert: { src: '/path/to/key/file' }
       }
   ])
```
<a name="CertificateList+resolveOne"></a>

### certificateList.resolveOne(url) ⇒ <code>[definition](#Certificate..definition)</code>
Matches the given url against the member certificates' allowed matches
and returns the certificate that can be used for the url.

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  
**Returns**: <code>[definition](#Certificate..definition)</code> - The matched certificate  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>String</code> | The url to find the certificate for |

<a name="PropertyList+insert"></a>

### certificateList.insert(item, [before])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index before the reference member.

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [before] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+insertAfter"></a>

### certificateList.insertAfter(item, [after])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index after the reference member.

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [after] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+append"></a>

### certificateList.append(item)
Adds or moves an item to the end of this list

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+prepend"></a>

### certificateList.prepend(item)
Adds or moves an item to the beginning of this list

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+add"></a>

### certificateList.add(item)
Add an item or item definition to this list

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  
**Todo**

- [ ] - remove item from original parent if already it has a parent
- validate that the original parent's constructor matches this parent's constructor


| Param | Type |
| --- | --- |
| item | <code>Object</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+remove"></a>

### certificateList.remove(predicate, context)
Removes all elements from the PropertyList for which the predicate returns truthy.

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| predicate | <code>function</code> &#124; <code>String</code> &#124; <code>Type</code> |  |
| context | <code>Object</code> | Optional context to bind the predicate to. |

<a name="PropertyList+clear"></a>

### certificateList.clear()
Removes all items in the list

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  
<a name="PropertyList+populate"></a>

### certificateList.populate(items)
Load one or more items

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+repopulate"></a>

### certificateList.repopulate(items)
Clears the list and adds new items.

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+all"></a>

### certificateList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  
<a name="PropertyList+one"></a>

### certificateList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference. If multiple values are allowed, the last value is returned.

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+get"></a>

### certificateList.get(key) ⇒ <code>PropertyList.Type</code>
Get the value of an item in this list. This is similar to [PropertyList.one](PropertyList.one) barring the fact that it
returns the value of the underlying type of the list content instead of the item itself.

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| key | <code>String</code> &#124; <code>function</code> | 

<a name="PropertyList+each"></a>

### certificateList.each()
Iterate on each item of this list

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  
<a name="PropertyList+filter"></a>

### certificateList.filter(rule)
**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 

<a name="PropertyList+find"></a>

### certificateList.find(rule, [context]) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
Find an item within the item group

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+map"></a>

### certificateList.map(iterator, context)
Iterates over the property list.

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| iterator | <code>function</code> | Function to call on each item. |
| context |  | Optional context, defaults to the PropertyList itself. |

<a name="PropertyList+count"></a>

### certificateList.count() ⇒ <code>Number</code>
Returns the length of the PropertyList

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  
<a name="PropertyList+idx"></a>

### certificateList.idx(index) ⇒ <code>PropertyList.Type</code>
Get a member of this list by it's index

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| index | <code>Number</code> | 

<a name="PropertyList+indexOf"></a>

### certificateList.indexOf(item) ⇒ <code>Number</code>
Find the index of an item in this list

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>Object</code> | 

<a name="PropertyList+has"></a>

### certificateList.has(item) ⇒ <code>Boolean</code>
Check whether an item exists in this list

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+eachParent"></a>

### certificateList.eachParent(iterator, [context])
Iterates over all parents of the property list

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| iterator | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+toObject"></a>

### certificateList.toObject() ⇒ <code>Object</code>
Converts a list of Properties into an object where key is `_postman_propertyIndexKey` and value is determined
by the `valueOf` function

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  
<a name="PropertyList+toString"></a>

### certificateList.toString() ⇒ <code>String</code>
Adds ability to convert a list to a string provided it's underlying format has unparse function defined

**Kind**: instance method of <code>[CertificateList](#CertificateList)</code>  
<a name="CertificateList.isCertificateList"></a>

### CertificateList.isCertificateList(obj) ⇒ <code>Boolean</code>
Checks if the given object is a CertificateList

**Kind**: static method of <code>[CertificateList](#CertificateList)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Certificate"></a>

## Certificate ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Certificate](#Certificate) ⇐ <code>[Property](#Property)</code>
    * [new Certificate([options])](#new_Certificate_new)
    * _instance_
        * [.id](#Certificate+id) : <code>String</code>
        * [.name](#Certificate+name) : <code>String</code>
        * [.matches](#Certificate+matches) : <code>UrlMatchPatternList</code>
        * [.key](#Certificate+key) : <code>Object</code>
        * [.cert](#Certificate+cert) : <code>Object</code>
        * [.passphrase](#Certificate+passphrase) : <code>Object</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.update([options])](#Certificate+update)
        * [.canApplyTo(url)](#Certificate+canApplyTo)
        * [.toJSON()](#Certificate+toJSON)
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _inner_
        * [~definition](#Certificate..definition)

<a name="new_Certificate_new"></a>

### new Certificate([options])
A Certificate definition that represents the ssl certificate
to be used for an url.
Properties can then use the `.toObjectResolved` function to procure an object representation of the property with
all the variable references replaced by corresponding values.


| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>[definition](#Certificate..definition)</code> | Object with matches, key, cert and passphrase |

**Example** *( Create a new Certificate)*  
```js

var Certificate = require('postman-collection').Certificate,
   certificate = new Certificate({
    name: 'Certificate for example.com',
    matches: ['example.com'],
    key: { src: '/User/path/to/certificate/key' },
    cert: { src: '/User/path/to/certificate' },
    passphrase: 'iampassphrase'
});
```
<a name="Certificate+id"></a>

### certificate.id : <code>String</code>
Unique identifier

**Kind**: instance property of <code>[Certificate](#Certificate)</code>  
**Overrides:** <code>[id](#Property+id)</code>  
<a name="Certificate+name"></a>

### certificate.name : <code>String</code>
Name for user reference

**Kind**: instance property of <code>[Certificate](#Certificate)</code>  
**Overrides:** <code>[name](#Property+name)</code>  
<a name="Certificate+matches"></a>

### certificate.matches : <code>UrlMatchPatternList</code>
List of match pattern

**Kind**: instance property of <code>[Certificate](#Certificate)</code>  
<a name="Certificate+key"></a>

### certificate.key : <code>Object</code>
Private Key

**Kind**: instance property of <code>[Certificate](#Certificate)</code>  
<a name="Certificate+cert"></a>

### certificate.cert : <code>Object</code>
Certificate

**Kind**: instance property of <code>[Certificate](#Certificate)</code>  
<a name="Certificate+passphrase"></a>

### certificate.passphrase : <code>Object</code>
passphrase

**Kind**: instance property of <code>[Certificate](#Certificate)</code>  
<a name="Property+disabled"></a>

### certificate.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Certificate](#Certificate)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### certificate.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Certificate](#Certificate)</code>  
**See**: Property#describe  
**Example** *(Accessing descriptions of all root items in a collection)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Log the description of all root items
myCollection.item.all().forEach(function (item) {
    console.log(item.name || 'Untitled Item');
    item.description && console.log(item.description.toString());
});
```
<a name="Certificate+update"></a>

### certificate.update([options])
Updates the certificate with the given properties

**Kind**: instance method of <code>[Certificate](#Certificate)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>[definition](#Certificate..definition)</code> | Object with matches, key, cert and passphrase |

<a name="Certificate+canApplyTo"></a>

### certificate.canApplyTo(url)
Checks if the certificate can be applied to a given url

**Kind**: instance method of <code>[Certificate](#Certificate)</code>  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>String</code> &#124; <code>[Url](#Url)</code> | The url string for which the certificate is checked for match. |

<a name="Certificate+toJSON"></a>

### certificate.toJSON()
Allows the serialization of a [Certificate](#Certificate)

This is overridden, in order to ensure that certificate contents are not accidentally serialized,
which can be a security risk.

**Kind**: instance method of <code>[Certificate](#Certificate)</code>  
**Overrides:** <code>[toJSON](#PropertyBase+toJSON)</code>  
<a name="Property+describe"></a>

### certificate.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Certificate](#Certificate)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| content | <code>String</code> |  | The content of the description can be provided here as a string. Note that it is expected that if the content is formatted in any other way than simple text, it should be specified in the subsequent `type` parameter. |
| [type] | <code>String</code> | <code>&quot;text/plain&quot;</code> | The type of the content can be one of the values mentioned in [format](#Description.format) enumeration - namely `text/plain`, `text/markdown` or `text/html`. |

**Example** *(Add a description to an instance of Collection)*  
```js
 var Collection = require('postman-collection').Collection,
    mycollection;

// create a blank collection
myCollection = new Collection();
myCollection.describe('Hey! This is a cool collection.');

console.log(myCollection.description.toString()); // read the description
```
<a name="PropertyBase+forEachParent"></a>

### certificate.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Certificate](#Certificate)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### certificate.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Certificate](#Certificate)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+meta"></a>

### certificate.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Certificate](#Certificate)</code>  
<a name="PropertyBase+parent"></a>

### certificate.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Certificate](#Certificate)</code>  
<a name="Certificate..definition"></a>

### Certificate~definition
The following is the object representation accepted as param for the Certificate constructor.
Also the type of the object returned when [toJSON](#PropertyBase+toJSON) or [Property#toObjectResolved](Property#toObjectResolved) is called on a
Certificate instance.

**Kind**: inner typedef of <code>[Certificate](#Certificate)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | A name for the certificate |
| matches | <code>Array</code> | A list of match patterns |
| key | <code>Object</code> | Object with path on the file system for private key file, as src |
| cert | <code>Object</code> | Object with path on the file system fot certificate file, as src |
| passphrase | <code>String</code> | The passphrase for the certificate key |

**Example** *(JSON definition of an example certificate object)*  
```js
{
    name: 'My certificate for example.com',
    matches: ['https://example.com/*'],
    key: { src: '/path/to/key' },
    cert: { src: '/User/path/to/certificate' },
    passphrase: 'iampassphrase'
}
```


 Tue, 25 Apr 2017 08:40:20 GMT