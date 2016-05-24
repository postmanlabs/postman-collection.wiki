<a name="Collection"></a>

## Collection ⇐ <code>[ItemGroup](#ItemGroup)</code>
**Kind**: global class  
**Extends:** <code>[ItemGroup](#ItemGroup)</code>  

* [Collection](#Collection) ⇐ <code>[ItemGroup](#ItemGroup)</code>
    * [new Collection([definition], [environments])](#new_Collection_new)
    * _instance_
        * [.variables](#Collection+variables) : <code>[VariableList](#VariableList)</code>
        * [.version](#Collection+version) : <code>[Version](#Version)</code>
        * [.events](#Collection+events) : <code>[EventList](#EventList)</code>
        * [.items](#ItemGroup+items) : <code>PropertyList.&lt;(Item\|ItemGroup)&gt;</code>
        * [.auth](#ItemGroup+auth) : <code>[RequestAuth](#RequestAuth)</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.describe(content, [type])](#Property+describe)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.isCollection(obj)](#Collection.isCollection) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#Collection..definition)

<a name="new_Collection_new"></a>

### new Collection([definition], [environments])
Create or load an instance of [Postman Collection](https://www.getpostman.com/docs/collections) as a JavaScript
object that can be manipulated easily.

A collection lets you group individual requests together. These requests can be further organized into folders to
accurately mirror your API. Requests can also store sample responses when saved in a collection. You can add
metadata like name and description too so that all the information that a developer needs to use your API is
available easily.


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#Collection..definition)</code> | Pass the initial definition of the collection (name, id, etc) as the `definition` parameter. The definition object is structured exactly as the collection format as defined in [https://www.schema.getpostman.com/](https://www.schema.getpostman.com/). This parameter is optional. That implies that you can create an empty instance of collection and add requests and other properties in order to build a new collection. |
| [environments] | <code>Array.&lt;Object&gt;</code> | The collection instance constructor accepts the second parameter as an array of environment objects. Environments objects store variable definitions that are inherited by [variables](#Collection+variables). These environment variables are usually the ones that are exported from the Postman App to use them with different collections. Refer to Postman [documentation on environment variables](https://www.getpostman.com/docs/environments). |

**Example** *(Load a Collection JSON file from disk)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    pretty = function (obj) { // function to neatly log the collection object to console
        return require('util').inspect(obj, {colors: true});
    },
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// log items at root level of the collection
console.log(inspect(myCollection));
```
**Example** *(Create a blank collection and write to file)*  
```js
var fs = require('fs'),
    Collection = require('postman-collection').Collection,
    mycollection;

myCollection = new Collection({
    info: {
        name: "my Collection"
    }
});

// log the collection to console to see its contents
fs.writeFileSync('myCollection.postman_collection', myCollection.toString());
```
<a name="Collection+variables"></a>

### collection.variables : <code>[VariableList](#VariableList)</code>
The `variables` property holds a list of variables that are associated with a Collection. These variables
are stored within a collection so that they can be re-used and replaced in rest of the collection. For
example, if one has a variable named `port` with value `8080`, then one can write a request [Url](#Url)
as `http://localhost:{{port}}/my/endpoint` and that will be replaced to form
`http://localhost:8080/my/endpoint`. **Collection Variables** are like
[environment variables](https://www.getpostman.com/docs/environments), but stored locally within a
collection.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Example** *(Creating a collection with variables)*  
```js
var fs = require('fs'),
    Collection = require('postman-collection').Collection,
    mycollection;

// Create a new empty collection.
myCollection = new Collection();

// Add a variable to the collection
myCollection.variables.add({
    id: 'apiBaseUrl',
    value: 'http://timeapi.org',
    type: 'string'
});

//Add a request that uses the variable that we just added.
myCollection.items.add({
    id: 'utc-time-now',
    name: 'Get the current time in UTC',
    request: '{{apiBaseUrl}}/utc/now'
});
```
<a name="Collection+version"></a>

### collection.version : <code>[Version](#Version)</code>
The `version` key in collection is used to express the version of the collection. It is useful in either
tracking development iteration of an API server or the version of an API itself. It can also be used to
represent the number of iterations of the collection as it is updated through its lifetime.

Version is expressed in [semver](http://semver.org/) format.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Optional**:   
**See**: [http://semver.org/](http://semver.org/)  
<a name="Collection+events"></a>

### collection.events : <code>[EventList](#EventList)</code>
In this list, one can define the [Script](#Script)s to be executed when an event is triggered. Events are
triggered before certain actions are taken on a Collection, Request, etc. For example, executing a
request causes the `prerequest` and the `test` events to be triggered.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Example** *(Executing a common test script for all requests in a collection)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Add an event listener to the collection that listens to the `test` event.
myCollection.events.add({
    listen: 'test',
    script: {
        exec: 'tests["Status code is 200"] = (responseCode.code === 200)'
    }
});
```
<a name="ItemGroup+items"></a>

### collection.items : <code>PropertyList.&lt;(Item\|ItemGroup)&gt;</code>
This is a [PropertyList](#PropertyList) that holds the list of [Item](#Item)s or [ItemGroup](#ItemGroup)s belonging to a
[Collection](#Collection) or to an [ItemGroup](#ItemGroup). Operation on an individual item in this list can be
performed using various functions available to a [PropertyList](#PropertyList).

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Example** *(Fetch empty ItemGroups in a list loaded from a file)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection,
    emptyGroups;
// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Filter items in Collection root that is an empty ItemGroup
emptyGroups = myCollection.items.filter(function (item) {
    return item && item.items && (item.items.count() === 0);
});

// Log the emptyGroups array to check it's contents
console.log(emptyGroups);
```
<a name="ItemGroup+auth"></a>

### collection.auth : <code>[RequestAuth](#RequestAuth)</code>
One can define the default authentication method required for every item that belongs to this list.
Individual [Request](#Request)s can override this in their own definitions. More on how to define an
authentication method is outlined in the [RequestAuth](#RequestAuth) property.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Example** *(Define an entire ItemGroup (folder) or Collection to follow Basic Auth)*  
```js
var fs = require('fs'),
    Collection = require('postman-collection').Collection,
    RequestAuth = require('postman-collection').RequestAuth,
    mycollection;

// Create a collection having two requests
myCollection = new Collection();
myCollection.items.add([
    { name: 'GET Request', request: 'https://echo.getpostman.com/get?auth=basic' },
    { name: 'PUT Request', request: 'https://echo.getpostman.com/put?auth=basic' }
]);

// Add basic auth to the Collection, to be applied on all requests.
myCollection.auth = new RequestAuth({
    type: 'basic',
    username: 'postman',
    password: 'password'
});
```
<a name="Property+id"></a>

### collection.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### collection.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
<a name="Property+disabled"></a>

### collection.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### collection.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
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
<a name="Property+describe"></a>

### collection.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Collection](#Collection)</code>  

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
<a name="PropertyBase+toJSON"></a>

### collection.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Collection](#Collection)</code>  
<a name="Collection.isCollection"></a>

### Collection.isCollection(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of [ItemGroup](#ItemGroup).

**Kind**: static method of <code>[Collection](#Collection)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Collection..definition"></a>

### Collection~definition
The following is the object structure accepted as constructor parameter while calling `new Collection(...)`. It is
also the structure exported when [toJSON](#PropertyBase+toJSON) or [Property#toObjectResolved](Property#toObjectResolved) is called on a
collection instance.

**Kind**: inner typedef of <code>[Collection](#Collection)</code>  
**See**: {ItemGroup~definition} - Since `Collection` inherits [ItemGroup](#ItemGroup), the properties supported by ItemGroup
are applicable as well.  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| info | <code>Object</code> | The meta information regarding the collection is provided as the `info` object. |
| info.id | <code>String</code> | Every collection is identified by the unique value of this property. It is recommended that you maintain the same id since changing the id usually implies that is a different collection than it was originally. |
| info.name | <code>String</code> | A collection's friendly name is defined by this property. You would want to set this field to a value that would allow you to easily identify this collection among a bunch of other collections. |
| info.version | <code>String</code> | Postman allows you to version your collections as they grow, and this field holds the version number. While optional, it is recommended that you use this field to its fullest extent. |
| item | <code>Array.&lt;(Item~definition\|ItemGroup~definition)&gt;</code> | Items are the basic unit for a Postman collection. You can think of them as corresponding to a single API endpoint. Each Item has one request and may have multiple API responses associated with it. |
| variable | <code>[Object.&lt;definition&gt;](#Variable..definition)</code> | Collection variables allow you to define a set of variables, that are a *part of the collection*, as opposed to environments, which are separate entities. |
| version | <code>String</code> &#124; <code>Version~definition</code> | Version of the collection expressed in [semver](http://semver.org/) format. |

**Example** *(JSON definition of an example collection)*  
```js
{
    "info": {
        "name": "My Postman Collection",
        "version": "1.0.0"
    }
    "item": [{
        "request": "{{base-url}}/get"
    }],
    "variables": [{
        "id": "base-url",
        "value": "https://echo.getpostman.com"
    }]
}
```
<a name="Cookie"></a>

## Cookie ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
**Kind**: global class  
**Extends:** <code>[PropertyBase](#new_PropertyBase_new)</code>  

* [Cookie](#Cookie) ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
    * [new Cookie(options)](#new_Cookie_new)
    * _instance_
        * [.name](#Cookie+name) : <code>String</code>
        * [.expires](#Cookie+expires) : <code>Date</code> &#124; <code>String</code>
        * [.maxAge](#Cookie+maxAge) : <code>Number</code>
        * [.domain](#Cookie+domain) : <code>String</code>
        * [.path](#Cookie+path) : <code>String</code>
        * [.secure](#Cookie+secure)
        * [.httpOnly](#Cookie+httpOnly)
        * [.hostOnly](#Cookie+hostOnly)
        * [.session](#Cookie+session)
        * [.value](#Cookie+value) : <code>String</code>
        * [.extensions](#Cookie+extensions) : <code>Array</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.parse(str)](#Cookie.parse) ⇒ <code>\*</code>

<a name="new_Cookie_new"></a>

### new Cookie(options)
A Postman Cookie definition that comprehensively represents an HTTP Cookie.


| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Pass the initial definition of the Cookie. |

<a name="Cookie+name"></a>

### cookie.name : <code>String</code>
The name of the cookie.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
<a name="Cookie+expires"></a>

### cookie.expires : <code>Date</code> &#124; <code>String</code>
Expires sets an expiry date for when a cookie gets deleted. It should either be a date object or
timestamp string of date.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Note**: The value for this option is a date in the format Wdy, DD-Mon-YYYY HH:MM:SS GMT such as
"Sat, 02 May 2009 23:38:25 GMT". Without the expires option, a cookie has a lifespan of a single session.
A session is defined as finished when the browser is shut down, so session cookies exist only while the
browser remains open. If the expires option is set to a date that appears in the past, then the cookie is
immediately deleted in browser.  
**Todo**

- [ ] Accept date object and convert stringified date (timestamp only) to date object

<a name="Cookie+maxAge"></a>

### cookie.maxAge : <code>Number</code>
Max-age sets the time in seconds for when a cookie will be deleted.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
<a name="Cookie+domain"></a>

### cookie.domain : <code>String</code>
Indicates the domain(s) for which the cookie should be sent.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Note**: By default, domain is set to the host name of the page setting the cookie, so the cookie value is sent
whenever a request is made to the same host name. The value set for the domain option must be part of the
host name that is sending the Set-Cookie header. The SDK does not perform this check, but the underlying
client that actually sends the request could do it automatically.  
<a name="Cookie+path"></a>

### cookie.path : <code>String</code>
**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Note**: On server, the default value for the path option is the path of the URL that sent the Set-Cookie header.  
<a name="Cookie+secure"></a>

### cookie.secure
A secure cookie will only be sent to the server when a request is made using SSL and the HTTPS protocol.
The idea that the contents of the cookie are of high value and could be potentially damaging to transmit
as clear text.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Type:**: <code>Boolean</code>  
<a name="Cookie+httpOnly"></a>

### cookie.httpOnly
The idea behind HTTP-only cookies is to instruct a browser that a cookie should never be accessible via
JavaScript through the document.cookie property. This feature was designed as a security measure to help
prevent cross-site scripting (XSS) attacks perpetrated by stealing cookies via JavaScript.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Type:**: <code>Boolean</code>  
<a name="Cookie+hostOnly"></a>

### cookie.hostOnly
**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Type:**: <code>Boolean</code>  
<a name="Cookie+session"></a>

### cookie.session
Indicates whether this is a Session Cookie.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Type:**: <code>Boolean</code>  
<a name="Cookie+value"></a>

### cookie.value : <code>String</code>
**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Note**: The commonly held belief is that cookie values must be URL-encoded, but this is a fallacy even
though it is the de facto implementation. The original specification indicates that only three types of
characters must be encoded: semicolon, comma, and white space. The specification indicates that URL
encoding may be used but stops short of requiring it. The RFC makes no mention of encoding whatsoever.
Still, almost all implementations perform some sort of URL encoding on cookie values.  
<a name="Cookie+extensions"></a>

### cookie.extensions : <code>Array</code>
Any extra parameters that are not strictly a part of the Cookie spec go here.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
<a name="PropertyBase+description"></a>

### cookie.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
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
<a name="PropertyBase+toJSON"></a>

### cookie.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
<a name="Cookie.parse"></a>

### Cookie.parse(str) ⇒ <code>\*</code>
Cookie header parser

**Kind**: static method of <code>[Cookie](#Cookie)</code>  
**Returns**: <code>\*</code> - A plain cookie options object, use it to create a new Cookie  

| Param |
| --- |
| str | 

<a name="Description"></a>

## Description
**Kind**: global class  

* [Description](#Description)
    * [new Description([definition])](#new_Description_new)
    * _instance_
        * [.content](#Description+content) : <code>String</code>
        * [.type](#Description+type) : <code>String</code>
        * [.update(content, [type])](#Description+update)
        * [.toString()](#Description+toString) ⇒ <code>String</code>
        * [.toJSON()](#Description+toJSON) ⇒ <code>Object</code>
    * _static_
        * [.format](#Description.format) : <code>enum</code>
        * [.isDescription(obj)](#Description.isDescription) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#Description..definition)

<a name="new_Description_new"></a>

### new Description([definition])
This is one of the properties that are (if provided) processed by all other properties. Any property can have an
instance of `Description` property assigned to it with the key name `description` and it should be treated as
something that "describes" the property within which it belongs. Usually this property is used to generate
documentation and other contextual information for a property in a Collection.


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#Description..definition)</code> &#124; <code>String</code> | The content of the description can be passed as a string when it is in `text/plain` format or otherwise be sent as part of an object adhering to the [definition](#Description..definition) structure having `content` and `format`. |

**Example** *(Add a description to an instance of Collection)*  
```js
 var SDK = require('postman-collection'),
    Collection = SDK.Collection,
    Description = SDK.Description,
    mycollection;

// create a blank collection
myCollection = new Collection();
myCollection.description = new Description({
    content: '&lt;h1&gt;Hello World&lt;/h1&gt;&lt;p&gt;I am a Collection&lt;/p&gt;',
    type: 'text/html'
});

// alternatively, you could also use the `.describe` method of any property to set or update the description of the
// property.
myCollection.describe('Hey! This is a cool collection.');
```
<a name="Description+content"></a>

### description.content : <code>String</code>
The raw content of the description

**Kind**: instance property of <code>[Description](#Description)</code>  
<a name="Description+type"></a>

### description.type : <code>String</code>
The mime-type of the description.

**Kind**: instance property of <code>[Description](#Description)</code>  
<a name="Description+update"></a>

### description.update(content, [type])
Updates the content of this description property.

**Kind**: instance method of <code>[Description](#Description)</code>  
**Todo**

- [ ] parse version of description


| Param | Type |
| --- | --- |
| content | <code>String</code> &#124; <code>[definition](#Description..definition)</code> | 
| [type] | <code>String</code> | 

<a name="Description+toString"></a>

### description.toString() ⇒ <code>String</code>
Processes the Description with the appropriate formatter as defined by [Description.type](Description.type)

**Kind**: instance method of <code>[Description](#Description)</code>  
<a name="Description+toJSON"></a>

### description.toJSON() ⇒ <code>Object</code>
Creates a JSON representation of the Description (as a plain Javascript object).

**Kind**: instance method of <code>[Description](#Description)</code>  
<a name="Description.format"></a>

### Description.format : <code>enum</code>
The default and supported description format handlers.

**Kind**: static enum property of <code>[Description](#Description)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| &quot;text/plain&quot; | <code>function</code> | <code></code> | Escapes HTML characters in the description content, and returns the result. |
| &quot;text/markdown&quot; | <code>function</code> | <code></code> | Returns HTML string generated after rendering raw markdown. |
| &quot;text/html&quot; | <code>function</code> | <code></code> | Removes blacklisted HTML tags from the Description. |

<a name="Description.isDescription"></a>

### Description.isDescription(obj) ⇒ <code>Boolean</code>
Checks whether a property is an instance of Description object.

**Kind**: static method of <code>[Description](#Description)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Description..definition"></a>

### Description~definition
**Kind**: inner typedef of <code>[Description](#Description)</code>  
**Properties**

| Name | Type |
| --- | --- |
| content | <code>String</code> | 
| format | <code>String</code> | 

<a name="EventList"></a>

## EventList ⇐ <code>[PropertyList](#PropertyList)</code>
**Kind**: global class  
**Extends:** <code>[PropertyList](#PropertyList)</code>  

* [EventList](#EventList) ⇐ <code>[PropertyList](#PropertyList)</code>
    * [new EventList()](#new_EventList_new)
    * _instance_
        * [.listeners(name)](#EventList+listeners) ⇒ <code>Array.&lt;event&gt;</code>
        * [.listenersOwn(name)](#EventList+listenersOwn) ⇒ <code>[Event](#Event)</code>
        * [.insert(item, [before])](#PropertyList+insert)
        * [.insertAfter(item, [after])](#PropertyList+insertAfter)
        * [.append(item)](#PropertyList+append)
        * [.prepend(item)](#PropertyList+prepend)
        * [.add(item)](#PropertyList+add)
        * [.remove(predicate, context)](#PropertyList+remove)
        * [.populate(items)](#PropertyList+populate)
        * [.clear()](#PropertyList+clear)
        * [.all()](#PropertyList+all) ⇒ <code>Object</code>
        * [.one(id)](#PropertyList+one) ⇒ <code>PropertyList.Type</code>
        * [.each()](#PropertyList+each)
        * [.filter(rule)](#PropertyList+filter)
        * [.find(rule, [context])](#PropertyList+find) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
        * [.map(iterator, context)](#PropertyList+map)
        * [.count()](#PropertyList+count) ⇒ <code>Number</code>
        * [.idx(index)](#PropertyList+idx) ⇒ <code>PropertyList.Type</code>
        * [.indexOf(item)](#PropertyList+indexOf) ⇒ <code>Number</code>
        * [.has(item)](#PropertyList+has) ⇒ <code>Boolean</code>
        * [.eachParent(iterator, [context])](#PropertyList+eachParent)
    * _static_
        * [.isEventList(obj)](#EventList.isEventList) ⇒ <code>boolean</code>

<a name="new_EventList_new"></a>

### new EventList()
A type of [PropertyList](#PropertyList), EventList handles resolving events from parents. If an [ItemGroup](#ItemGroup) contains
a set of events, each [Item](#Item) in that group will inherit those events from its parent, and so on.

<a name="EventList+listeners"></a>

### eventList.listeners(name) ⇒ <code>Array.&lt;event&gt;</code>
Returns an array of listeners filtered by the listener name

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| name | <code>String</code> | 

<a name="EventList+listenersOwn"></a>

### eventList.listenersOwn(name) ⇒ <code>[Event](#Event)</code>
Returns all events with specific listeners only within this list. Refer to [listeners](#EventList+listeners) for
procuring all inherited events

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 

<a name="PropertyList+insert"></a>

### eventList.insert(item, [before])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index before the reference member.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [before] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+insertAfter"></a>

### eventList.insertAfter(item, [after])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index after the reference member.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [after] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+append"></a>

### eventList.append(item)
Adds or moves an item to the end of this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+prepend"></a>

### eventList.prepend(item)
Adds or moves an item to the beginning of this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+add"></a>

### eventList.add(item)
Add an item or item definition to this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  
**Todo**

- [ ] - remove item from original parent if already it has a parent
- validate that the original parent's constructor matches this parent's constructor


| Param | Type |
| --- | --- |
| item | <code>Object</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+remove"></a>

### eventList.remove(predicate, context)
Removes all elements from the PropertyList for which the predicate returns truthy.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| predicate | <code>function</code> &#124; <code>String</code> &#124; <code>Type</code> |  |
| context | <code>Object</code> | Optional context to bind the predicate to. |

<a name="PropertyList+populate"></a>

### eventList.populate(items)
Load one or more items

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+clear"></a>

### eventList.clear()
Removes all items in the list

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+all"></a>

### eventList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+one"></a>

### eventList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+each"></a>

### eventList.each()
Iterate on each item of this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+filter"></a>

### eventList.filter(rule)
**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 

<a name="PropertyList+find"></a>

### eventList.find(rule, [context]) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
Find an item within the item group

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+map"></a>

### eventList.map(iterator, context)
Iterates over the property list.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| iterator | <code>function</code> | Function to call on each item. |
| context |  | Optional context, defaults to the PropertyList itself. |

<a name="PropertyList+count"></a>

### eventList.count() ⇒ <code>Number</code>
Returns the length of the PropertyList

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+idx"></a>

### eventList.idx(index) ⇒ <code>PropertyList.Type</code>
Get a member of this list by it's index

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| index | <code>Number</code> | 

<a name="PropertyList+indexOf"></a>

### eventList.indexOf(item) ⇒ <code>Number</code>
Find the index of an item in this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>Object</code> | 

<a name="PropertyList+has"></a>

### eventList.has(item) ⇒ <code>Boolean</code>
Check whether an item exists in this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+eachParent"></a>

### eventList.eachParent(iterator, [context])
Iterates over all parents of the property list

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| iterator | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="EventList.isEventList"></a>

### EventList.isEventList(obj) ⇒ <code>boolean</code>
Checks if the given object is an EventList.

**Kind**: static method of <code>[EventList](#EventList)</code>  

| Param |
| --- |
| obj | 

<a name="Event"></a>

## Event ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Event](#Event) ⇐ <code>[Property](#Property)</code>
    * [new Event(definition)](#new_Event_new)
    * _instance_
        * [.listen](#Event+listen) : <code>String</code>
        * [.script](#Event+script) : <code>[Script](#Script)</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.update(options)](#Event+update)
        * [.describe(content, [type])](#Property+describe)
        * [.toJSON()](#PropertyBase+toJSON)
    * _inner_
        * [~definition](#Event..definition)

<a name="new_Event_new"></a>

### new Event(definition)
A Postman event definition that refers to an event to be listened to and a script reference or definition to be
executed.


| Param | Type | Description |
| --- | --- | --- |
| definition | <code>[definition](#Event..definition)</code> | Pass the initial definition of the event (name, id, listener name, etc) as the options parameter. |

<a name="Event+listen"></a>

### event.listen : <code>String</code>
Name of the event that this instance is intended to listen to.

**Kind**: instance property of <code>[Event](#Event)</code>  
<a name="Event+script"></a>

### event.script : <code>[Script](#Script)</code>
The script that is to be executed when this event is triggered.

**Kind**: instance property of <code>[Event](#Event)</code>  
<a name="Property+id"></a>

### event.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Event](#Event)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### event.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Event](#Event)</code>  
<a name="Property+disabled"></a>

### event.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Event](#Event)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### event.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Event](#Event)</code>  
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
<a name="Event+update"></a>

### event.update(options)
Update an event

**Kind**: instance method of <code>[Event](#Event)</code>  

| Param | Type |
| --- | --- |
| options | <code>[definition](#Event..definition)</code> | 

<a name="Property+describe"></a>

### event.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Event](#Event)</code>  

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
<a name="PropertyBase+toJSON"></a>

### event.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Event](#Event)</code>  
<a name="Event..definition"></a>

### Event~definition
**Kind**: inner typedef of <code>[Event](#Event)</code>  
**Properties**

| Name | Type |
| --- | --- |
| listen | <code>String</code> | 
| script | <code>[Script](#Script)</code> | 

<a name="FormParam"></a>

## FormParam
**Kind**: global class  

* [FormParam](#FormParam)
    * [new FormParam(options)](#new_FormParam_new)
    * _instance_
        * [.toString()](#FormParam+toString) ⇒ <code>String</code>
    * _static_
        * [.parse(query)](#FormParam.parse) ⇒ <code>Array</code>

<a name="new_FormParam_new"></a>

### new FormParam(options)
Represents a Form Data parameter, which can exist in request body.


| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> &#124; <code>String</code> | Pass the initial definition of the form data parameter (key, value) as the                        options parameter. |

<a name="FormParam+toString"></a>

### formParam.toString() ⇒ <code>String</code>
Converts the FormParameter to a single param string

**Kind**: instance method of <code>[FormParam](#FormParam)</code>  
<a name="FormParam.parse"></a>

### FormParam.parse(query) ⇒ <code>Array</code>
Parse a form data string into an array of objects, where each object contains a key and a value.

**Kind**: static method of <code>[FormParam](#FormParam)</code>  

| Param | Type |
| --- | --- |
| query | <code>String</code> | 

<a name="Header"></a>

## Header ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Header](#Header) ⇐ <code>[Property](#Property)</code>
    * [new Header(options)](#new_Header_new)
    * _instance_
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.toString()](#Header+toString) ⇒ <code>String</code>
        * [.describe(content, [type])](#Property+describe)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.parse(headerString)](#Header.parse) ⇒ <code>Object</code>

<a name="new_Header_new"></a>

### new Header(options)
Represents an HTTP header, for requests or for responses.


| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Pass the initial definition of the header (key, value) as the options parameter. |

<a name="Property+id"></a>

### header.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Header](#Header)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### header.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Header](#Header)</code>  
<a name="Property+disabled"></a>

### header.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Header](#Header)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### header.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Header](#Header)</code>  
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
<a name="Header+toString"></a>

### header.toString() ⇒ <code>String</code>
Converts the header to a single header string

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="Property+describe"></a>

### header.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Header](#Header)</code>  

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
<a name="PropertyBase+toJSON"></a>

### header.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="Header.parse"></a>

### Header.parse(headerString) ⇒ <code>Object</code>
Parses a multi line header string into individual header key-value pairs.

**Kind**: static method of <code>[Header](#Header)</code>  

| Param |
| --- |
| headerString | 

<a name="ItemGroup"></a>

## ItemGroup ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [ItemGroup](#ItemGroup) ⇐ <code>[Property](#Property)</code>
    * [new ItemGroup([definition])](#new_ItemGroup_new)
    * _instance_
        * [.items](#ItemGroup+items) : <code>PropertyList.&lt;(Item\|ItemGroup)&gt;</code>
        * [.auth](#ItemGroup+auth) : <code>[RequestAuth](#RequestAuth)</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.describe(content, [type])](#Property+describe)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.isItemGroup(obj)](#ItemGroup.isItemGroup) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#ItemGroup..definition)

<a name="new_ItemGroup_new"></a>

### new ItemGroup([definition])
An ItemGroup represents a composite list of [Item](#Item) or ItemGroup. In terms of Postman App, ItemGroup
represents a "Folder". This allows one to group Items into subsets that can have their own meaning. An
ItemGroup also allows one to define a subset of common properties to be applied to each Item within it. For
example, a `test` event defined on an ItemGroup is executed while testing any Item that belongs to that group.
Similarly, ItemGroups can have a common {@RequestAuth} defined so that every [Request](#Request), when processed,
requires to be authenticated using the `auth` defined in the group.

Essentially, [Collection](#Collection) too is a special type of ItemGroup ;-).


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#ItemGroup..definition)</code> | While creating a new instance of ItemGroup, one can provide the initial configuration of the item group with the requests it contains, the authentication applied to all requests, events that the requests responds to, etc. |

**Example** *(Add a new ItemGroup to a collection instance)*  
```js
var Collection = require('postman-collection').Collection,
    ItemGroup = require('postman-collection').ItemGroup,
    myCollection;

myCollection = new Collection(); // create an empty collection
myCollection.add(new ItemGroup({ // add a folder called "blank folder"
    "name": "This is a blank folder"
}));
```
<a name="ItemGroup+items"></a>

### itemGroup.items : <code>PropertyList.&lt;(Item\|ItemGroup)&gt;</code>
This is a [PropertyList](#PropertyList) that holds the list of [Item](#Item)s or [ItemGroup](#ItemGroup)s belonging to a
[Collection](#Collection) or to an [ItemGroup](#ItemGroup). Operation on an individual item in this list can be
performed using various functions available to a [PropertyList](#PropertyList).

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
**Example** *(Fetch empty ItemGroups in a list loaded from a file)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection,
    emptyGroups;
// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Filter items in Collection root that is an empty ItemGroup
emptyGroups = myCollection.items.filter(function (item) {
    return item && item.items && (item.items.count() === 0);
});

// Log the emptyGroups array to check it's contents
console.log(emptyGroups);
```
<a name="ItemGroup+auth"></a>

### itemGroup.auth : <code>[RequestAuth](#RequestAuth)</code>
One can define the default authentication method required for every item that belongs to this list.
Individual [Request](#Request)s can override this in their own definitions. More on how to define an
authentication method is outlined in the [RequestAuth](#RequestAuth) property.

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
**Example** *(Define an entire ItemGroup (folder) or Collection to follow Basic Auth)*  
```js
var fs = require('fs'),
    Collection = require('postman-collection').Collection,
    RequestAuth = require('postman-collection').RequestAuth,
    mycollection;

// Create a collection having two requests
myCollection = new Collection();
myCollection.items.add([
    { name: 'GET Request', request: 'https://echo.getpostman.com/get?auth=basic' },
    { name: 'PUT Request', request: 'https://echo.getpostman.com/put?auth=basic' }
]);

// Add basic auth to the Collection, to be applied on all requests.
myCollection.auth = new RequestAuth({
    type: 'basic',
    username: 'postman',
    password: 'password'
});
```
<a name="Property+id"></a>

### itemGroup.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### itemGroup.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
<a name="Property+disabled"></a>

### itemGroup.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### itemGroup.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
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
<a name="Property+describe"></a>

### itemGroup.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  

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
<a name="PropertyBase+toJSON"></a>

### itemGroup.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  
<a name="ItemGroup.isItemGroup"></a>

### ItemGroup.isItemGroup(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of [ItemGroup](#ItemGroup).

**Kind**: static method of <code>[ItemGroup](#ItemGroup)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="ItemGroup..definition"></a>

### ItemGroup~definition
The following defines the object (or JSON) structure that one can pass to the ItemGroup while creating a new
ItemGroup instance. This is also the object structure returned when `.toJSON()` is called on an ItemGroup instance.

**Kind**: inner typedef of <code>[ItemGroup](#ItemGroup)</code>  
**Properties**

| Name | Type |
| --- | --- |
| item | <code>Array.&lt;(ItemGroup~definition\|Item~definition)&gt;</code> | 
| auth | <code>Array.&lt;RequestAuth~definition&gt;</code> | 
| event | <code>[Array.&lt;definition&gt;](#Event..definition)</code> | 

**Example**  
```js
{
    "name": "Echo Get Requests",
    "id": "echo-get-requests",
    "item": [{
        "request": "https://echo.getpostman.com/get"
    }, {
        "request": "https://echo.getpostman.com/headers"
    }],
    "auth": {
        "type": "basic",
        "basic": {
            "username": "jean",
            "password": "{{somethingsecret}}"
        }
    },
    "event": [{
        "listen": "prerequest",
        "script: {
            "type": "text/javascript",
            "exec": "console.log(new Date())"
        }
    }]
}
```
<a name="Item"></a>

## Item ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Item](#Item) ⇐ <code>[Property](#Property)</code>
    * [new Item([definition])](#new_Item_new)
    * _instance_
        * [.request](#Item+request) : <code>[Request](#Request)</code>
        * [.responses](#Item+responses) : <code>[PropertyList.&lt;Response&gt;](#Response)</code>
        * [.events](#Item+events) : <code>[EventList](#EventList)</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.getEvents(name)](#Item+getEvents) ⇒ <code>[Array.&lt;Event&gt;](#Event)</code>
        * [.describe(content, [type])](#Property+describe)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.isItem(obj)](#Item.isItem) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#Item..definition)

<a name="new_Item_new"></a>

### new Item([definition])
A Postman Collection Item that holds your request definition, responses and other stuff. An Item essentially is
a HTTP request definition along with the sample responses and test scripts clubbed together. One or more of these
items can be grouped together and placed in an [ItemGroup](#ItemGroup) and as such forms a [Collection](#Collection) of
requests.


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#Item..definition)</code> | While creating a new instance of Item, one can provide the initial configuration of the item with the the request it sends, the expected sample responses, tests, etc |

**Example** *(Add a new Item to a folder in a collection instance)*  
```js
var Collection = require('postman-collection').Collection,
    Item = require('postman-collection').Item,
    myCollection;

myCollection = new Collection({
    "item": [{
        "id": "my-folder-1",
        "name": "The solo folder in this collection",
        "item": [] // blank array indicates this is a folder
    }]
}); // create a collection with an empty folder
// add a request to "my-folder-1" that sends a GET request
myCollection.items.one("my-folder-1").add(new Item({
    "name": "Send a GET request",
    "id": "my-get-request"
    "request": {
        "url": 'https://echo.getpostman.com/get",
        "method": "GET"
    }
}));
```
<a name="Item+request"></a>

### item.request : <code>[Request](#Request)</code>
The instance of the [Request](#Request) object inside an Item defines the HTTP request that is supposed to be
sent. It further contains the request method, url, request body, etc.

**Kind**: instance property of <code>[Item](#Item)</code>  
<a name="Item+responses"></a>

### item.responses : <code>[PropertyList.&lt;Response&gt;](#Response)</code>
An Item also contains a list of sample responses that is expected when the request defined in the item is
executed. The sample responses are useful in elaborating API usage and is also useful for other
integrations that use the sample responses to do something - say a mock service.

**Kind**: instance property of <code>[Item](#Item)</code>  
<a name="Item+events"></a>

### item.events : <code>[EventList](#EventList)</code>
Events are a set of of [Script](#Script)s that are executed when certain activities are triggered on an
Item. For example, on defining an event that listens to the "test" event, would cause the associated
script of the event to be executed when the test runs.

**Kind**: instance property of <code>[Item](#Item)</code>  
**Example** *(Add a script to be executed on &quot;prerequest&quot; event)*  
```js
var Collection = require('postman-collection').Collection,
    Item = require('postman-collection').Item,
    myCollection;

myCollection = new Collection({
    "item": [{
        "name": "Send a GET request",
        "id": "my-get-request"
        "request": {
            "url": 'https://echo.getpostman.com/get",
            "method": "GET"
        }
    }]
}); // create a collection with one request

// add a pre-request script to the event list
myCollection.items.one('my-get-request').events.add({
    "listen": "prerequest",
    "script": {
        "type": "text/javascript",
        "exec": "console.log(new Date())"
    }
});
```
<a name="Property+id"></a>

### item.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Item](#Item)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### item.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Item](#Item)</code>  
<a name="Property+disabled"></a>

### item.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Item](#Item)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### item.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Item](#Item)</code>  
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
<a name="Item+getEvents"></a>

### item.getEvents(name) ⇒ <code>[Array.&lt;Event&gt;](#Event)</code>
Returns [Event](#Event)s corresponding to a particular event name. If no name is given, returns all events. This
is useful when you want to trigger all associated scripts for an event.

**Kind**: instance method of <code>[Item](#Item)</code>  
**Draft**:   
**Todo**

- [ ] decide appropriate verb names based on the fact that it gets events for a specific listener name


| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | one of the available event types such as `test`, `prerequest`, `postrequest`, etc. |

**Example** *(Get all events for an item and evaluate their scripts)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// assuming the collection has a request called "my-request-1" in root, we get it's test events
myCollection.items.one("my-request-1").getEvents("test").forEach(function (event) {
    event.script && eval(event.script.toSource());
});
```
<a name="Property+describe"></a>

### item.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Item](#Item)</code>  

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
<a name="PropertyBase+toJSON"></a>

### item.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Item](#Item)</code>  
<a name="Item.isItem"></a>

### Item.isItem(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of PostmanItem.

**Kind**: static method of <code>[Item](#Item)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Item..definition"></a>

### Item~definition
The following defines the object (or JSON) structure that one can pass to the Item while creating a new Item
instance. This is also the object structure returned when `.toJSON()` is called on an Item instance.

**Kind**: inner typedef of <code>[Item](#Item)</code>  
**Todo**

- [ ] add response and event to example

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| request | <code>Request~definition</code> | A request represents an HTTP request. If a string, the string is assumed to be the request URL and the method is assumed to be 'GET'. |
| responses | <code>Array.&lt;Response~definition&gt;</code> | Sample responses for this request can be stored along with the item definition. |
| events | <code>[Array.&lt;definition&gt;](#Event..definition)</code> | Postman allows you to configure scripts to run when specific events occur. These scripts are stored here, and can be referenced in the collection by their id. |

**Example**  
```js
{
    "name": "Get Headers from Echo",
    "id": "my-request-1",
    "description": "Makes a GET call to echo service and returns the client headers that were sent",

    "request": {
        "url": "https://echo.getpostman.com/headers",
        "method": "GET"
    }
}
```
<a name="PropertyList"></a>

## PropertyList
**Kind**: global class  
**Todo**

- [ ] - document stuff


* [PropertyList](#PropertyList)
    * _instance_
        * [.insert(item, [before])](#PropertyList+insert)
        * [.insertAfter(item, [after])](#PropertyList+insertAfter)
        * [.append(item)](#PropertyList+append)
        * [.prepend(item)](#PropertyList+prepend)
        * [.add(item)](#PropertyList+add)
        * [.remove(predicate, context)](#PropertyList+remove)
        * [.populate(items)](#PropertyList+populate)
        * [.clear()](#PropertyList+clear)
        * [.all()](#PropertyList+all) ⇒ <code>Object</code>
        * [.one(id)](#PropertyList+one) ⇒ <code>PropertyList.Type</code>
        * [.each()](#PropertyList+each)
        * [.filter(rule)](#PropertyList+filter)
        * [.find(rule, [context])](#PropertyList+find) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
        * [.map(iterator, context)](#PropertyList+map)
        * [.count()](#PropertyList+count) ⇒ <code>Number</code>
        * [.idx(index)](#PropertyList+idx) ⇒ <code>PropertyList.Type</code>
        * [.indexOf(item)](#PropertyList+indexOf) ⇒ <code>Number</code>
        * [.has(item)](#PropertyList+has) ⇒ <code>Boolean</code>
        * [.eachParent(iterator, [context])](#PropertyList+eachParent)
    * _static_
        * [.isPropertyList(obj)](#PropertyList.isPropertyList) ⇒ <code>Boolean</code>

<a name="PropertyList+insert"></a>

### propertyList.insert(item, [before])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index before the reference member.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [before] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+insertAfter"></a>

### propertyList.insertAfter(item, [after])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index after the reference member.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [after] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+append"></a>

### propertyList.append(item)
Adds or moves an item to the end of this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+prepend"></a>

### propertyList.prepend(item)
Adds or moves an item to the beginning of this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+add"></a>

### propertyList.add(item)
Add an item or item definition to this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
**Todo**

- [ ] - remove item from original parent if already it has a parent
- validate that the original parent's constructor matches this parent's constructor


| Param | Type |
| --- | --- |
| item | <code>Object</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+remove"></a>

### propertyList.remove(predicate, context)
Removes all elements from the PropertyList for which the predicate returns truthy.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| predicate | <code>function</code> &#124; <code>String</code> &#124; <code>Type</code> |  |
| context | <code>Object</code> | Optional context to bind the predicate to. |

<a name="PropertyList+populate"></a>

### propertyList.populate(items)
Load one or more items

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+clear"></a>

### propertyList.clear()
Removes all items in the list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+all"></a>

### propertyList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+one"></a>

### propertyList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+each"></a>

### propertyList.each()
Iterate on each item of this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+filter"></a>

### propertyList.filter(rule)
**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 

<a name="PropertyList+find"></a>

### propertyList.find(rule, [context]) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
Find an item within the item group

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+map"></a>

### propertyList.map(iterator, context)
Iterates over the property list.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| iterator | <code>function</code> | Function to call on each item. |
| context |  | Optional context, defaults to the PropertyList itself. |

<a name="PropertyList+count"></a>

### propertyList.count() ⇒ <code>Number</code>
Returns the length of the PropertyList

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+idx"></a>

### propertyList.idx(index) ⇒ <code>PropertyList.Type</code>
Get a member of this list by it's index

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| index | <code>Number</code> | 

<a name="PropertyList+indexOf"></a>

### propertyList.indexOf(item) ⇒ <code>Number</code>
Find the index of an item in this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>Object</code> | 

<a name="PropertyList+has"></a>

### propertyList.has(item) ⇒ <code>Boolean</code>
Check whether an item exists in this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+eachParent"></a>

### propertyList.eachParent(iterator, [context])
Iterates over all parents of the property list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| iterator | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList.isPropertyList"></a>

### PropertyList.isPropertyList(obj) ⇒ <code>Boolean</code>
Checks whether an object is a PropertyList

**Kind**: static method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Property"></a>

## Property ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
**Kind**: global class  
**Extends:** <code>[PropertyBase](#new_PropertyBase_new)</code>  
**See**: Property~definition  

* [Property](#Property) ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
    * [new Property([definition])](#new_Property_new)
    * _instance_
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.describe(content, [type])](#Property+describe)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.replaceSubstitutions(str, variables)](#Property.replaceSubstitutions) ⇒ <code>String</code>
        * [.replaceSubstitutionsIn(obj, variables, [mutate])](#Property.replaceSubstitutionsIn) ⇒ <code>Object</code>
    * _inner_
        * [~definition](#Property..definition)

<a name="new_Property_new"></a>

### new Property([definition])
The Property class forms the base of all postman collection SDK elements. This is to be used only for SDK
development or to extend the SDK with additional functionalities. All SDK classes (constructors) that are
supposed to be identifyable (i.e. ones that can have a `name` and `id`) are derived from this class.

For more information on what is the structure of the `definition` the function parameter, have a look at
[definition](#Property..definition).

> This is intended to be a private class except for those who want to extend the SDK itself and add more
> functionalities.


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#Property..definition)</code> | Every constructor inherited from `Property` is required to call the super constructor function. This implies that construction parameters of every inherited member is propagated to be sent up to this point. |

<a name="Property+id"></a>

### property.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Property](#Property)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### property.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Property](#Property)</code>  
<a name="Property+disabled"></a>

### property.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Property](#Property)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### property.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Property](#Property)</code>  
**Overrides:** <code>[description](#PropertyBase+description)</code>  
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
<a name="Property+describe"></a>

### property.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Property](#Property)</code>  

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
<a name="PropertyBase+toJSON"></a>

### property.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Property](#Property)</code>  
<a name="Property.replaceSubstitutions"></a>

### Property.replaceSubstitutions(str, variables) ⇒ <code>String</code>
This function accepts a string followed by a number of variable sources as arguments. One or more variable
sources can be provided and it will use the one that has the value in left-to-right order.

**Kind**: static method of <code>[Property](#Property)</code>  

| Param | Type |
| --- | --- |
| str | <code>String</code> | 
| variables | <code>[VariableList](#VariableList)</code> &#124; <code>Object</code> &#124; <code>Array.&lt;(VariableList\|Object)&gt;</code> | 

<a name="Property.replaceSubstitutionsIn"></a>

### Property.replaceSubstitutionsIn(obj, variables, [mutate]) ⇒ <code>Object</code>
This function accepts an object followed by a number of variable sources as arguments. One or more variable
sources can be provided and it will use the one that has the value in left-to-right order.

**Kind**: static method of <code>[Property](#Property)</code>  

| Param | Type | Default |
| --- | --- | --- |
| obj | <code>Object</code> |  | 
| variables | <code>Array.&lt;(VariableList\|Object)&gt;</code> |  | 
| [mutate] | <code>Boolean</code> | <code>false</code> | 

<a name="Property..definition"></a>

### Property~definition
**Kind**: inner typedef of <code>[Property](#Property)</code>  
**Properties**

| Name | Type |
| --- | --- |
| id | <code>String</code> | 
| name | <code>String</code> | 
| disabled | <code>Boolean</code> | 

<a name="QueryParam"></a>

## QueryParam ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [QueryParam](#QueryParam) ⇐ <code>[Property](#Property)</code>
    * [new QueryParam(options)](#new_QueryParam_new)
    * _instance_
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.toString()](#QueryParam+toString) ⇒ <code>String</code>
        * [.describe(content, [type])](#Property+describe)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.parse(query)](#QueryParam.parse) ⇒ <code>Array</code>
        * [.unparse(params)](#QueryParam.unparse) ⇒ <code>string</code>

<a name="new_QueryParam_new"></a>

### new QueryParam(options)
Represents a URL query parameter, which can exist in request URL or POST data.


| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> &#124; <code>String</code> | Pass the initial definition of the query parameter (key, value) as the                        options parameter. |

<a name="Property+id"></a>

### queryParam.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[QueryParam](#QueryParam)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### queryParam.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[QueryParam](#QueryParam)</code>  
<a name="Property+disabled"></a>

### queryParam.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[QueryParam](#QueryParam)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### queryParam.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[QueryParam](#QueryParam)</code>  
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
<a name="QueryParam+toString"></a>

### queryParam.toString() ⇒ <code>String</code>
Converts the QueryParameter to a single param string

**Kind**: instance method of <code>[QueryParam](#QueryParam)</code>  
<a name="Property+describe"></a>

### queryParam.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[QueryParam](#QueryParam)</code>  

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
<a name="PropertyBase+toJSON"></a>

### queryParam.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[QueryParam](#QueryParam)</code>  
<a name="QueryParam.parse"></a>

### QueryParam.parse(query) ⇒ <code>Array</code>
Parse a query string into an array of objects, where each object contains a key and a value.

**Kind**: static method of <code>[QueryParam](#QueryParam)</code>  

| Param | Type |
| --- | --- |
| query | <code>String</code> | 

<a name="QueryParam.unparse"></a>

### QueryParam.unparse(params) ⇒ <code>string</code>
Create a query string from array of parameters (or object of key-values).

**Kind**: static method of <code>[QueryParam](#QueryParam)</code>  

| Param |
| --- |
| params | 

<a name="RequestAuth"></a>

## RequestAuth ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [RequestAuth](#RequestAuth) ⇐ <code>[Property](#Property)</code>
    * [new RequestAuth(options)](#new_RequestAuth_new)
    * _instance_
        * [.type](#RequestAuth+type) : <code>authTypes</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.update(options, [type])](#RequestAuth+update)
        * [.use(type)](#RequestAuth+use)
        * [.describe(content, [type])](#Property+describe)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.authenticationTypes](#RequestAuth.authenticationTypes) : <code>enum</code>
        * [.authorize(request)](#RequestAuth.authorize)

<a name="new_RequestAuth_new"></a>

### new RequestAuth(options)
A Postman Auth definition that comprehensively represents different types of auth mechanisms available.


| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Pass the initial definition of the Auth. |

<a name="RequestAuth+type"></a>

### requestAuth.type : <code>authTypes</code>
**Kind**: instance property of <code>[RequestAuth](#RequestAuth)</code>  
<a name="Property+id"></a>

### requestAuth.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[RequestAuth](#RequestAuth)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### requestAuth.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[RequestAuth](#RequestAuth)</code>  
<a name="Property+disabled"></a>

### requestAuth.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[RequestAuth](#RequestAuth)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### requestAuth.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[RequestAuth](#RequestAuth)</code>  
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
<a name="RequestAuth+update"></a>

### requestAuth.update(options, [type])
Update the parameters of a specific authentication type. If none is provided then it uses the one marked as to be
used.

**Kind**: instance method of <code>[RequestAuth](#RequestAuth)</code>  

| Param | Type |
| --- | --- |
| options | <code>Object</code> | 
| [type] | <code>AuthTypes</code> | 

<a name="RequestAuth+use"></a>

### requestAuth.use(type)
Sets the authentication type to be used by this item.

**Kind**: instance method of <code>[RequestAuth](#RequestAuth)</code>  

| Param | Type |
| --- | --- |
| type | <code>String</code> | 

<a name="Property+describe"></a>

### requestAuth.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[RequestAuth](#RequestAuth)</code>  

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
<a name="PropertyBase+toJSON"></a>

### requestAuth.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[RequestAuth](#RequestAuth)</code>  
<a name="RequestAuth.authenticationTypes"></a>

### RequestAuth.authenticationTypes : <code>enum</code>
Enum for all the Auth types

**Kind**: static enum property of <code>[RequestAuth](#RequestAuth)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| awsv4 | <code>string</code> | <code>&quot;&quot;</code> | Handler used for the AWS Signature v4 authentication. |
| basic | <code>string</code> | <code>&quot;&quot;</code> | HTTP Basic Authentication Handler. |
| digest | <code>string</code> | <code>&quot;&quot;</code> | HTTP Digest Authentication Handler |
| hawk | <code>string</code> | <code>&quot;&quot;</code> | Hawk Authentication Handler |
| noauth | <code>string</code> | <code>&quot;&quot;</code> | Handler used in case Authentication set in an [ItemGroup](#ItemGroup) needs to be overridden to a no-op. |
| oauth1 | <code>string</code> | <code>&quot;&quot;</code> | A handler for OAuth 1.0a protocol. |
| oauth2 | <code>string</code> | <code>&quot;&quot;</code> | OAuth2 Handler stores information such as callback URL, etc. However, the token added to the request is not stored here, since it is a part of headers or URL parameters. |

<a name="RequestAuth.authorize"></a>

### RequestAuth.authorize(request)
Authorize a Request, by adding required parameters such as headers, query-params, etc.

**Kind**: static method of <code>[RequestAuth](#RequestAuth)</code>  

| Param |
| --- |
| request | 

<a name="RequestBody"></a>

## RequestBody ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
**Kind**: global class  
**Extends:** <code>[PropertyBase](#new_PropertyBase_new)</code>  

* [RequestBody](#RequestBody) ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
    * [new RequestBody(options)](#new_RequestBody_new)
    * _instance_
        * [.mode](#RequestBody+mode) : <code>String</code>
        * [.raw](#RequestBody+raw) : <code>String</code>
        * [.urlencoded](#RequestBody+urlencoded) : <code>[PropertyList.&lt;QueryParam&gt;](#QueryParam)</code>
        * [.formdata](#RequestBody+formdata) : <code>[PropertyList.&lt;FormParam&gt;](#FormParam)</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.update(options)](#RequestBody+update)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.MODES](#RequestBody.MODES) : <code>enum</code>

<a name="new_RequestBody_new"></a>

### new RequestBody(options)
RequestBody holds data related to the request body. By default, it provides a nice wrapper for url-encoded,
form-data, and raw types of request bodies.


| Param | Type |
| --- | --- |
| options | <code>Object</code> | 

<a name="RequestBody+mode"></a>

### requestBody.mode : <code>String</code>
Indicates the type of request data to use.

**Kind**: instance property of <code>[RequestBody](#RequestBody)</code>  
<a name="RequestBody+raw"></a>

### requestBody.raw : <code>String</code>
If the request has raw body data associated with it, the data is held in this field.

**Kind**: instance property of <code>[RequestBody](#RequestBody)</code>  
<a name="RequestBody+urlencoded"></a>

### requestBody.urlencoded : <code>[PropertyList.&lt;QueryParam&gt;](#QueryParam)</code>
Any URL encoded body params go here.

**Kind**: instance property of <code>[RequestBody](#RequestBody)</code>  
<a name="RequestBody+formdata"></a>

### requestBody.formdata : <code>[PropertyList.&lt;FormParam&gt;](#FormParam)</code>
Form data parameters for this request are held in this field.

**Kind**: instance property of <code>[RequestBody](#RequestBody)</code>  
<a name="PropertyBase+description"></a>

### requestBody.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[RequestBody](#RequestBody)</code>  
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
<a name="RequestBody+update"></a>

### requestBody.update(options)
Set the content of this request data

**Kind**: instance method of <code>[RequestBody](#RequestBody)</code>  

| Param |
| --- |
| options | 

<a name="PropertyBase+toJSON"></a>

### requestBody.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[RequestBody](#RequestBody)</code>  
<a name="RequestBody.MODES"></a>

### RequestBody.MODES : <code>enum</code>
MODES

**Kind**: static enum property of <code>[RequestBody](#RequestBody)</code>  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| raw | <code>string</code> | <code>&quot;raw&quot;</code> | 
| formdata | <code>string</code> | <code>&quot;formdata&quot;</code> | 
| urlencoded | <code>string</code> | <code>&quot;urlencoded&quot;</code> | 

<a name="Request"></a>

## Request ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Request](#Request) ⇐ <code>[Property](#Property)</code>
    * [new Request(options)](#new_Request_new)
    * [.url](#Request+url) : <code>[Url](#Url)</code>
    * [.method](#Request+method) : <code>String</code>
    * [.headers](#Request+headers) : <code>[PropertyList.&lt;Header&gt;](#Header)</code>
    * [.body](#Request+body) : <code>[RequestBody](#RequestBody)</code> &#124; <code>undefined</code>
    * [.auth](#Request+auth) : <code>[RequestAuth](#RequestAuth)</code>
    * [.id](#Property+id) : <code>String</code>
    * [.name](#Property+name) : <code>String</code>
    * [.disabled](#Property+disabled) : <code>Boolean</code>
    * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
    * [.getHeaders(options)](#Request+getHeaders)
    * [.forEachHeader(callback)](#Request+forEachHeader)
    * [.addHeader(header)](#Request+addHeader)
    * [.removeHeader(toRemove, options)](#Request+removeHeader)
    * [.addQueryParams(params)](#Request+addQueryParams)
    * [.removeQueryParams(params)](#Request+removeQueryParams)
    * [.toJSON()](#Request+toJSON) ⇒ <code>Object</code>
    * [.clone()](#Request+clone) ⇒ <code>[Request](#Request)</code>
    * [.describe(content, [type])](#Property+describe)

<a name="new_Request_new"></a>

### new Request(options)
A Postman HTTP request object


| Param | Type |
| --- | --- |
| options | <code>Object</code> | 

<a name="Request+url"></a>

### request.url : <code>[Url](#Url)</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Request+method"></a>

### request.method : <code>String</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Request+headers"></a>

### request.headers : <code>[PropertyList.&lt;Header&gt;](#Header)</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Request+body"></a>

### request.body : <code>[RequestBody](#RequestBody)</code> &#124; <code>undefined</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Request+auth"></a>

### request.auth : <code>[RequestAuth](#RequestAuth)</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Property+id"></a>

### request.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Request](#Request)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### request.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Property+disabled"></a>

### request.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Request](#Request)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### request.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Request](#Request)</code>  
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
<a name="Request+getHeaders"></a>

### request.getHeaders(options)
Returns an object where the key is a header name and value is the header value.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Note**: If multiple headers are present in the same collection with same name, but different case
(E.g "x-forward-port" and "X-Forward-Port", and `options.ignoreCase` is set to true, the result will contain
the value of the header which occurs the last.  

| Param | Type | Description |
| --- | --- | --- |
| options |  |  |
| options.ignoreCase | <code>Boolean</code> | When set to "true", will ensure that all the header keys are lower case. |

<a name="Request+forEachHeader"></a>

### request.forEachHeader(callback)
Calls the given callback on each Header object contained within the request.

**Kind**: instance method of <code>[Request](#Request)</code>  

| Param |
| --- |
| callback | 

<a name="Request+addHeader"></a>

### request.addHeader(header)
Adds a header to the PropertyList of headers.

**Kind**: instance method of <code>[Request](#Request)</code>  

| Param | Type | Description |
| --- | --- | --- |
| header | <code>PostmanHeader</code> &#124; <code>Object</code> | Can be a {PostmanHeader} object,                      or a raw header object. |

<a name="Request+removeHeader"></a>

### request.removeHeader(toRemove, options)
Removes a header from the request.

**Kind**: instance method of <code>[Request](#Request)</code>  

| Param | Type | Description |
| --- | --- | --- |
| toRemove | <code>String</code> &#124; <code>PostmanHeader</code> | A header object to remove, or a string containing the header key. |
| options |  |  |
| options.ignoreCase | <code>Boolean</code> | If set to true, ignores case while removing the header. |

<a name="Request+addQueryParams"></a>

### request.addQueryParams(params)
Add query parameters to the request.

//TODO: Rename this? @shamasis

**Kind**: instance method of <code>[Request](#Request)</code>  

| Param | Type |
| --- | --- |
| params | <code>[Array.&lt;QueryParam&gt;](#QueryParam)</code> &#124; <code>String</code> | 

<a name="Request+removeQueryParams"></a>

### request.removeQueryParams(params)
Removes parameters passed in params.

**Kind**: instance method of <code>[Request](#Request)</code>  

| Param | Type |
| --- | --- |
| params | <code>String</code> &#124; <code>Array</code> | 

<a name="Request+toJSON"></a>

### request.toJSON() ⇒ <code>Object</code>
Converts the Request to a plain JavaScript object, which is also how the request is
represented in a collection file.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Overrides:** <code>[toJSON](#PropertyBase+toJSON)</code>  
<a name="Request+clone"></a>

### request.clone() ⇒ <code>[Request](#Request)</code>
Creates a clone of this request

**Kind**: instance method of <code>[Request](#Request)</code>  
<a name="Property+describe"></a>

### request.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Request](#Request)</code>  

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
<a name="Response"></a>

## Response ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Response](#Response) ⇐ <code>[Property](#Property)</code>
    * [new Response(options)](#new_Response_new)
    * _instance_
        * [.originalRequest](#Response+originalRequest) : <code>[Request](#Request)</code>
        * [.status](#Response+status) : <code>String</code>
        * [.code](#Response+code) : <code>Number</code>
        * [.headers](#Response+headers) : <code>[PropertyList.&lt;Header&gt;](#Header)</code>
        * [.body](#Response+body) : <code>String</code>
        * [.cookies](#Response+cookies) : <code>[PropertyList.&lt;Cookie&gt;](#Cookie)</code>
        * [.responseTime](#Response+responseTime) : <code>Number</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.describe(content, [type])](#Property+describe)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.HTTP_REASON_PHRASES](#Response.HTTP_REASON_PHRASES) : <code>enum</code>

<a name="new_Response_new"></a>

### new Response(options)
Response holds data related to the request body. By default, it provides a nice wrapper for url-encoded,
form-data, and raw types of request bodies.


| Param | Type |
| --- | --- |
| options | <code>Object</code> | 

<a name="Response+originalRequest"></a>

### response.originalRequest : <code>[Request](#Request)</code>
**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Response+status"></a>

### response.status : <code>String</code>
**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Response+code"></a>

### response.code : <code>Number</code>
**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Response+headers"></a>

### response.headers : <code>[PropertyList.&lt;Header&gt;](#Header)</code>
**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Response+body"></a>

### response.body : <code>String</code>
**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Response+cookies"></a>

### response.cookies : <code>[PropertyList.&lt;Cookie&gt;](#Cookie)</code>
**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Response+responseTime"></a>

### response.responseTime : <code>Number</code>
Time taken for the request to complete.

**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Property+id"></a>

### response.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Response](#Response)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### response.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Property+disabled"></a>

### response.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Response](#Response)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### response.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Response](#Response)</code>  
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
<a name="Property+describe"></a>

### response.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Response](#Response)</code>  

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
<a name="PropertyBase+toJSON"></a>

### response.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Response](#Response)</code>  
<a name="Response.HTTP_REASON_PHRASES"></a>

### Response.HTTP_REASON_PHRASES : <code>enum</code>
Enum for all the HTTP Reason phrases

**Kind**: static enum property of <code>[Response](#Response)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| 100 | <code>string</code> | <code>&quot;Continue&quot;</code> | 
| 101 | <code>string</code> | <code>&quot;Switching Protocols&quot;</code> | 
| 102 | <code>string</code> | <code>&quot;Processing&quot;</code> | 
| 200 | <code>string</code> | <code>&quot;OK&quot;</code> | 
| 201 | <code>string</code> | <code>&quot;Created&quot;</code> | 
| 202 | <code>string</code> | <code>&quot;Accepted&quot;</code> | 
| 203 | <code>string</code> | <code>&quot;Non-authoritative Information&quot;</code> | 
| 204 | <code>string</code> | <code>&quot;No Content&quot;</code> | 
| 205 | <code>string</code> | <code>&quot;Reset Content&quot;</code> | 
| 206 | <code>string</code> | <code>&quot;Partial Content&quot;</code> | 
| 207 | <code>string</code> | <code>&quot;Multi-Status&quot;</code> | 
| 208 | <code>string</code> | <code>&quot;Already Reported&quot;</code> | 
| 226 | <code>string</code> | <code>&quot;IM Used&quot;</code> | 
| 300 | <code>string</code> | <code>&quot;Multiple Choices&quot;</code> | 
| 301 | <code>string</code> | <code>&quot;Moved Permanently&quot;</code> | 
| 302 | <code>string</code> | <code>&quot;Found&quot;</code> | 
| 303 | <code>string</code> | <code>&quot;See Other&quot;</code> | 
| 304 | <code>string</code> | <code>&quot;Not Modified&quot;</code> | 
| 305 | <code>string</code> | <code>&quot;Use Proxy&quot;</code> | 
| 307 | <code>string</code> | <code>&quot;Temporary Redirect&quot;</code> | 
| 308 | <code>string</code> | <code>&quot;Permanent Redirect&quot;</code> | 
| 400 | <code>string</code> | <code>&quot;Bad Request&quot;</code> | 
| 401 | <code>string</code> | <code>&quot;Unauthorized&quot;</code> | 
| 402 | <code>string</code> | <code>&quot;Payment Required&quot;</code> | 
| 403 | <code>string</code> | <code>&quot;Forbidden&quot;</code> | 
| 404 | <code>string</code> | <code>&quot;Not Found&quot;</code> | 
| 405 | <code>string</code> | <code>&quot;Method Not Allowed&quot;</code> | 
| 406 | <code>string</code> | <code>&quot;Not Acceptable&quot;</code> | 
| 407 | <code>string</code> | <code>&quot;Proxy Authentication Required&quot;</code> | 
| 408 | <code>string</code> | <code>&quot;Request Timeout&quot;</code> | 
| 409 | <code>string</code> | <code>&quot;Conflict&quot;</code> | 
| 410 | <code>string</code> | <code>&quot;Gone&quot;</code> | 
| 411 | <code>string</code> | <code>&quot;Length Required&quot;</code> | 
| 412 | <code>string</code> | <code>&quot;Precondition Failed&quot;</code> | 
| 413 | <code>string</code> | <code>&quot;Payload Too Large&quot;</code> | 
| 414 | <code>string</code> | <code>&quot;Request-URI Too Long&quot;</code> | 
| 415 | <code>string</code> | <code>&quot;Unsupported Media Type&quot;</code> | 
| 416 | <code>string</code> | <code>&quot;Requested Range Not Satisfiable&quot;</code> | 
| 417 | <code>string</code> | <code>&quot;Expectation Failed&quot;</code> | 
| 418 | <code>string</code> | <code>&quot;I&#x27;m a teapot&quot;</code> | 
| 421 | <code>string</code> | <code>&quot;Misdirected Request&quot;</code> | 
| 422 | <code>string</code> | <code>&quot;Unprocessable Entity&quot;</code> | 
| 423 | <code>string</code> | <code>&quot;Locked&quot;</code> | 
| 424 | <code>string</code> | <code>&quot;Failed Dependency&quot;</code> | 
| 426 | <code>string</code> | <code>&quot;Upgrade Required&quot;</code> | 
| 428 | <code>string</code> | <code>&quot;Precondition Required&quot;</code> | 
| 429 | <code>string</code> | <code>&quot;Too Many Requests&quot;</code> | 
| 431 | <code>string</code> | <code>&quot;Request Header Fields Too Large&quot;</code> | 
| 451 | <code>string</code> | <code>&quot;Unavailable For Legal Reasons&quot;</code> | 
| 499 | <code>string</code> | <code>&quot;Client Closed Request&quot;</code> | 
| 500 | <code>string</code> | <code>&quot;Internal Server Error&quot;</code> | 
| 501 | <code>string</code> | <code>&quot;Not Implemented&quot;</code> | 
| 502 | <code>string</code> | <code>&quot;Bad Gateway&quot;</code> | 
| 503 | <code>string</code> | <code>&quot;Service Unavailable&quot;</code> | 
| 504 | <code>string</code> | <code>&quot;Gateway Timeout&quot;</code> | 
| 505 | <code>string</code> | <code>&quot;HTTP Version Not Supported&quot;</code> | 
| 506 | <code>string</code> | <code>&quot;Variant Also Negotiates&quot;</code> | 
| 507 | <code>string</code> | <code>&quot;Insufficient Storage&quot;</code> | 
| 508 | <code>string</code> | <code>&quot;Loop Detected&quot;</code> | 
| 510 | <code>string</code> | <code>&quot;Not Extended&quot;</code> | 
| 511 | <code>string</code> | <code>&quot;Network Authentication Required&quot;</code> | 
| 599 | <code>string</code> | <code>&quot;Network Connect Timeout Error&quot;</code> | 

<a name="Script"></a>

## Script ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Script](#Script) ⇐ <code>[Property](#Property)</code>
    * [new Script(options)](#new_Script_new)
    * [.type](#Script+type) : <code>string</code>
    * [.src](#Script+src) : <code>[Url](#Url)</code>
    * [.exec](#Script+exec) : <code>Array.&lt;string&gt;</code>
    * [.id](#Property+id) : <code>String</code>
    * [.name](#Property+name) : <code>String</code>
    * [.disabled](#Property+disabled) : <code>Boolean</code>
    * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
    * [.toSource()](#Script+toSource) ⇒ <code>String</code>
    * [.describe(content, [type])](#Property+describe)
    * [.toJSON()](#PropertyBase+toJSON)

<a name="new_Script_new"></a>

### new Script(options)
Postman scripts that are executed upon events on a collection  / request such as test and pre request


| Param | Type |
| --- | --- |
| options | <code>Object</code> | 

<a name="Script+type"></a>

### script.type : <code>string</code>
**Kind**: instance property of <code>[Script](#Script)</code>  
**Extends:** <code>Script.prototype</code>  
<a name="Script+src"></a>

### script.src : <code>[Url](#Url)</code>
**Kind**: instance property of <code>[Script](#Script)</code>  
**Extends:** <code>Script.prototype</code>  
<a name="Script+exec"></a>

### script.exec : <code>Array.&lt;string&gt;</code>
**Kind**: instance property of <code>[Script](#Script)</code>  
**Extends:** <code>Script.prototype</code>  
<a name="Property+id"></a>

### script.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Script](#Script)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### script.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Script](#Script)</code>  
<a name="Property+disabled"></a>

### script.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Script](#Script)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### script.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Script](#Script)</code>  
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
<a name="Script+toSource"></a>

### script.toSource() ⇒ <code>String</code>
Converts the script lines array to a single source string

**Kind**: instance method of <code>[Script](#Script)</code>  
<a name="Property+describe"></a>

### script.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Script](#Script)</code>  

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
<a name="PropertyBase+toJSON"></a>

### script.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Script](#Script)</code>  
<a name="Url"></a>

## Url ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
**Kind**: global class  
**Extends:** <code>[PropertyBase](#new_PropertyBase_new)</code>  

* [Url](#Url) ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
    * [new Url(options)](#new_Url_new)
    * _instance_
        * [.auth](#Url+auth) : <code>String</code>
        * [.protocol](#Url+protocol) : <code>String</code>
        * [.port](#Url+port) : <code>String</code>
        * [.path](#Url+path) : <code>Array.&lt;String&gt;</code>
        * [.hash](#Url+hash) : <code>String</code>
        * [.host](#Url+host) : <code>Array.&lt;String&gt;</code>
        * [.query](#Url+query) : <code>[PropertyList.&lt;QueryParam&gt;](#QueryParam)</code>
        * [.variables](#Url+variables) : <code>[VariableList](#VariableList)</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.update(url)](#Url+update)
        * [.addQueryParams(params)](#Url+addQueryParams)
        * [.removeQueryParams(params)](#Url+removeQueryParams)
        * ~~[.toString()](#Url+toString) ⇒ <code>string</code>~~
        * [.getPath(options)](#Url+getPath) ⇒ <code>string</code>
        * [.getQueryString()](#Url+getQueryString) ⇒ <code>String</code>
        * [.getPathWithQuery()](#Url+getPathWithQuery) ⇒ <code>\*</code> &#124; <code>string</code>
        * [.getOAuth1BaseUrl()](#Url+getOAuth1BaseUrl)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.parse(url)](#Url.parse) ⇒ <code>Object</code>

<a name="new_Url_new"></a>

### new Url(options)
Defines a URL


| Param | Type |
| --- | --- |
| options | <code>Object</code> &#124; <code>String</code> | 

<a name="Url+auth"></a>

### url.auth : <code>String</code>
**Kind**: instance property of <code>[Url](#Url)</code>  
<a name="Url+protocol"></a>

### url.protocol : <code>String</code>
**Kind**: instance property of <code>[Url](#Url)</code>  
<a name="Url+port"></a>

### url.port : <code>String</code>
**Kind**: instance property of <code>[Url](#Url)</code>  
<a name="Url+path"></a>

### url.path : <code>Array.&lt;String&gt;</code>
**Kind**: instance property of <code>[Url](#Url)</code>  
<a name="Url+hash"></a>

### url.hash : <code>String</code>
**Kind**: instance property of <code>[Url](#Url)</code>  
<a name="Url+host"></a>

### url.host : <code>Array.&lt;String&gt;</code>
**Kind**: instance property of <code>[Url](#Url)</code>  
<a name="Url+query"></a>

### url.query : <code>[PropertyList.&lt;QueryParam&gt;](#QueryParam)</code>
**Kind**: instance property of <code>[Url](#Url)</code>  
<a name="Url+variables"></a>

### url.variables : <code>[VariableList](#VariableList)</code>
**Kind**: instance property of <code>[Url](#Url)</code>  
<a name="PropertyBase+description"></a>

### url.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Url](#Url)</code>  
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
<a name="Url+update"></a>

### url.update(url)
Set a URL

**Kind**: instance method of <code>[Url](#Url)</code>  
**Draft**:   

| Param | Type |
| --- | --- |
| url | <code>String</code> &#124; <code>Object</code> | 

<a name="Url+addQueryParams"></a>

### url.addQueryParams(params)
Add query parameters to the URL.

**Kind**: instance method of <code>[Url](#Url)</code>  

| Param | Type | Description |
| --- | --- | --- |
| params | <code>Object</code> &#124; <code>String</code> | Key value pairs to add to the URL. |

<a name="Url+removeQueryParams"></a>

### url.removeQueryParams(params)
Removes query parameters from the URL.

**Kind**: instance method of <code>[Url](#Url)</code>  
**Note**: Input should *not* be a query string.  

| Param | Type | Description |
| --- | --- | --- |
| params | <code>[Array.&lt;QueryParam&gt;](#QueryParam)</code> &#124; <code>Array.&lt;String&gt;</code> &#124; <code>String</code> | Params should be an array of strings, or an array of actual query parameters, or a string containing the parameter key. |

<a name="Url+toString"></a>

### ~~url.toString() ⇒ <code>string</code>~~
***Deprecated***

Unparses a {PostmanUrl} into a string.

**Kind**: instance method of <code>[Url](#Url)</code>  
<a name="Url+getPath"></a>

### url.getPath(options) ⇒ <code>string</code>
Returns the request path, with a leading '/'.

**Kind**: instance method of <code>[Url](#Url)</code>  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> |  |
| options.unresolved | <code>Object</code> | If set to true, path variables will not be processed |

<a name="Url+getQueryString"></a>

### url.getQueryString() ⇒ <code>String</code>
Returns the stringified query string for this URL.

**Kind**: instance method of <code>[Url](#Url)</code>  
<a name="Url+getPathWithQuery"></a>

### url.getPathWithQuery() ⇒ <code>\*</code> &#124; <code>string</code>
Returns the complete path, including the query string.

**Kind**: instance method of <code>[Url](#Url)</code>  
**Example**  
```js
/something/postman?hi=notbye
```
<a name="Url+getOAuth1BaseUrl"></a>

### url.getOAuth1BaseUrl()
Returns a OAuth1.0-a compatible representation of the request URL, also called "Base URL".
For details, http://oauth.net/core/1.0a/#anchor13

todo: should we ignore the auth parameters of the URL or not? (the standard does not mention them)
we currently are.

**Kind**: instance method of <code>[Url](#Url)</code>  
<a name="PropertyBase+toJSON"></a>

### url.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Url](#Url)</code>  
<a name="Url.parse"></a>

### Url.parse(url) ⇒ <code>Object</code>
Parses a string to a PostmanUrl, decomposing the URL into it's constitutent parts, such as
path, host, port, etc.

**Kind**: static method of <code>[Url](#Url)</code>  

| Param | Type |
| --- | --- |
| url | <code>String</code> | 

<a name="VariableList"></a>

## VariableList ⇐ <code>[PropertyList](#PropertyList)</code>
**Kind**: global class  
**Extends:** <code>[PropertyList](#PropertyList)</code>  

* [VariableList](#VariableList) ⇐ <code>[PropertyList](#PropertyList)</code>
    * [new VariableList(populate, environment, global)](#new_VariableList_new)
    * [.replace(str, [overrides])](#VariableList+replace) ⇒ <code>String</code>
    * [.substitute(obj, [overrides], [mutate])](#VariableList+substitute) ⇒ <code>Array</code> &#124; <code>Object</code>
    * [.insert(item, [before])](#PropertyList+insert)
    * [.insertAfter(item, [after])](#PropertyList+insertAfter)
    * [.append(item)](#PropertyList+append)
    * [.prepend(item)](#PropertyList+prepend)
    * [.add(item)](#PropertyList+add)
    * [.remove(predicate, context)](#PropertyList+remove)
    * [.populate(items)](#PropertyList+populate)
    * [.clear()](#PropertyList+clear)
    * [.all()](#PropertyList+all) ⇒ <code>Object</code>
    * [.one(id)](#PropertyList+one) ⇒ <code>PropertyList.Type</code>
    * [.each()](#PropertyList+each)
    * [.filter(rule)](#PropertyList+filter)
    * [.find(rule, [context])](#PropertyList+find) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
    * [.map(iterator, context)](#PropertyList+map)
    * [.count()](#PropertyList+count) ⇒ <code>Number</code>
    * [.idx(index)](#PropertyList+idx) ⇒ <code>PropertyList.Type</code>
    * [.indexOf(item)](#PropertyList+indexOf) ⇒ <code>Number</code>
    * [.has(item)](#PropertyList+has) ⇒ <code>Boolean</code>
    * [.eachParent(iterator, [context])](#PropertyList+eachParent)

<a name="new_VariableList_new"></a>

### new VariableList(populate, environment, global)

| Param | Type |
| --- | --- |
| populate | <code>Object</code> | 
| environment | <code>Object</code> | 
| global | <code>Object</code> | 

<a name="VariableList+replace"></a>

### variableList.replace(str, [overrides]) ⇒ <code>String</code>
Replaces the variable tokens inside a string with its actual values.

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| str | <code>String</code> |  |
| [overrides] | <code>Object</code> | additional objects to lookup for variable values |

<a name="VariableList+substitute"></a>

### variableList.substitute(obj, [overrides], [mutate]) ⇒ <code>Array</code> &#124; <code>Object</code>
Recursively replace strings in an object with instances of variables. Note that it clones the original object. If
the `mutate` param is set to true, then it replaces the same object instead of creating a new one.

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| obj | <code>Array</code> &#124; <code>Object</code> |  |  |
| [overrides] | <code>Array.&lt;Object&gt;</code> |  | additional objects to lookup for variable values |
| [mutate] | <code>Boolean</code> | <code>false</code> |  |

<a name="PropertyList+insert"></a>

### variableList.insert(item, [before])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index before the reference member.

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [before] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+insertAfter"></a>

### variableList.insertAfter(item, [after])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index after the reference member.

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [after] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+append"></a>

### variableList.append(item)
Adds or moves an item to the end of this list

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+prepend"></a>

### variableList.prepend(item)
Adds or moves an item to the beginning of this list

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+add"></a>

### variableList.add(item)
Add an item or item definition to this list

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  
**Todo**

- [ ] - remove item from original parent if already it has a parent
- validate that the original parent's constructor matches this parent's constructor


| Param | Type |
| --- | --- |
| item | <code>Object</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+remove"></a>

### variableList.remove(predicate, context)
Removes all elements from the PropertyList for which the predicate returns truthy.

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| predicate | <code>function</code> &#124; <code>String</code> &#124; <code>Type</code> |  |
| context | <code>Object</code> | Optional context to bind the predicate to. |

<a name="PropertyList+populate"></a>

### variableList.populate(items)
Load one or more items

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+clear"></a>

### variableList.clear()
Removes all items in the list

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  
<a name="PropertyList+all"></a>

### variableList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  
<a name="PropertyList+one"></a>

### variableList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+each"></a>

### variableList.each()
Iterate on each item of this list

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  
<a name="PropertyList+filter"></a>

### variableList.filter(rule)
**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 

<a name="PropertyList+find"></a>

### variableList.find(rule, [context]) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
Find an item within the item group

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+map"></a>

### variableList.map(iterator, context)
Iterates over the property list.

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| iterator | <code>function</code> | Function to call on each item. |
| context |  | Optional context, defaults to the PropertyList itself. |

<a name="PropertyList+count"></a>

### variableList.count() ⇒ <code>Number</code>
Returns the length of the PropertyList

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  
<a name="PropertyList+idx"></a>

### variableList.idx(index) ⇒ <code>PropertyList.Type</code>
Get a member of this list by it's index

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| index | <code>Number</code> | 

<a name="PropertyList+indexOf"></a>

### variableList.indexOf(item) ⇒ <code>Number</code>
Find the index of an item in this list

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>Object</code> | 

<a name="PropertyList+has"></a>

### variableList.has(item) ⇒ <code>Boolean</code>
Check whether an item exists in this list

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+eachParent"></a>

### variableList.eachParent(iterator, [context])
Iterates over all parents of the property list

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| iterator | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="Variable"></a>

## Variable ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Variable](#Variable) ⇐ <code>[Property](#Property)</code>
    * [new Variable([definition])](#new_Variable_new)
    * _instance_
        * [.type](#Variable+type) : <code>[types](#Variable.types)</code>
        * [.value](#Variable+value) : <code>\*</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.get()](#Variable+get) ⇒ <code>[types](#Variable.types)</code>
        * [.set(value)](#Variable+set)
        * [.valueOf([value])](#Variable+valueOf) ⇒ <code>\*</code>
        * [.toString()](#Variable+toString) ⇒ <code>String</code>
        * [.cast(value)](#Variable+cast) ⇒ <code>\*</code>
        * [.valueType(typeName)](#Variable+valueType) ⇒ <code>String</code>
        * [.update(options)](#Variable+update)
        * [.describe(content, [type])](#Property+describe)
        * [.toJSON()](#PropertyBase+toJSON)
    * _static_
        * [.types](#Variable.types) : <code>enum</code>
        * [.isVariable(obj)](#Variable.isVariable) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#Variable..definition) : <code>Object</code>

<a name="new_Variable_new"></a>

### new Variable([definition])
A variable inside a collection is similar to variables in any programming construct. The variable has an
identifier name (provided by its id) and a value. A variable is optionally accompanied by a variable type. One
or more variables can be associated with a collection and can be referred from anywhere else in the collection
using the double-brace {{variable-id}} format.

Properties can then use the `.toObjectResolved` function to procure an object representation of the property with
all the variable references replaced by corresponding values.


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#Variable..definition)</code> | Specify the initial value and type of the variable. |

<a name="Variable+type"></a>

### variable.type : <code>[types](#Variable.types)</code>
**Kind**: instance property of <code>[Variable](#Variable)</code>  
<a name="Variable+value"></a>

### variable.value : <code>\*</code>
**Kind**: instance property of <code>[Variable](#Variable)</code>  
<a name="Property+id"></a>

### variable.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Variable](#Variable)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### variable.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Variable](#Variable)</code>  
<a name="Property+disabled"></a>

### variable.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Variable](#Variable)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### variable.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Variable](#Variable)</code>  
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
<a name="Variable+get"></a>

### variable.get() ⇒ <code>[types](#Variable.types)</code>
Gets the value of the variable

**Kind**: instance method of <code>[Variable](#Variable)</code>  
<a name="Variable+set"></a>

### variable.set(value)
Sets the value of the variable

**Kind**: instance method of <code>[Variable](#Variable)</code>  

| Param | Type |
| --- | --- |
| value | <code>\*</code> | 

<a name="Variable+valueOf"></a>

### variable.valueOf([value]) ⇒ <code>\*</code>
An alias of this.get and this.set

**Kind**: instance method of <code>[Variable](#Variable)</code>  

| Param | Type |
| --- | --- |
| [value] | <code>\*</code> | 

<a name="Variable+toString"></a>

### variable.toString() ⇒ <code>String</code>
**Kind**: instance method of <code>[Variable](#Variable)</code>  
<a name="Variable+cast"></a>

### variable.cast(value) ⇒ <code>\*</code>
Typecasts a value to the [types](#Variable.types) of this [Variable](#Variable). Returns the value of the variable
converted to the type specified in [type](#Variable+type).

**Kind**: instance method of <code>[Variable](#Variable)</code>  

| Param | Type |
| --- | --- |
| value | <code>\*</code> | 

<a name="Variable+valueType"></a>

### variable.valueType(typeName) ⇒ <code>String</code>
Sets or gets the type of the value

**Kind**: instance method of <code>[Variable](#Variable)</code>  
**Returns**: <code>String</code> - - returns the current type of the variable from the list of [types](#Variable.types)  

| Param | Type |
| --- | --- |
| typeName | <code>String</code> | 

<a name="Variable+update"></a>

### variable.update(options)
Updates the type and value of a variable from an object or JSON definition of the variable.

**Kind**: instance method of <code>[Variable](#Variable)</code>  

| Param | Type |
| --- | --- |
| options | <code>[definition](#Variable..definition)</code> | 

<a name="Property+describe"></a>

### variable.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Variable](#Variable)</code>  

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
<a name="PropertyBase+toJSON"></a>

### variable.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Variable](#Variable)</code>  
<a name="Variable.types"></a>

### Variable.types : <code>enum</code>
The possible supported types of a variable is defined here. The keys defined here are the possible values of
[type](#Variable+type).

Additional variable types can be supported by adding the type-casting function to this enumeration.

**Kind**: static enum property of <code>[Variable](#Variable)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| string | <code>function</code> | <code>String</code> | When a variable's `type` is set to "string", it ensures that [get](#Variable+get) converts the value of the variable to a string before returning the data. |
| boolean | <code>function</code> | <code>Boolean</code> | A boolean type of variable can either be set to `true` or `false`. Any other value set is converted to Boolean when procured from [get](#Variable+get). |
| number | <code>function</code> | <code>Number</code> | A "number" type variable ensures that the value is always represented as a number. A non-number type value is returned as `NaN`. |
| any | <code>function</code> | <code></code> | Free-form type of a value. This is the default for any variable, unless specified otherwise. It ensures that the variable can store data in any type and no conversion is done while using [get](#Variable+get). |

<a name="Variable.isVariable"></a>

### Variable.isVariable(obj) ⇒ <code>Boolean</code>
**Kind**: static method of <code>[Variable](#Variable)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Variable..definition"></a>

### Variable~definition : <code>Object</code>
The object representation of a Variable consists the variable value and type. It also optionally includes the `id`
and a friendly `name` of the variable. The `id` and the `name` of a variable is usually managed and used when a
variable is made part of a [VariableList](#VariableList) instance.

**Kind**: inner typedef of <code>[Variable](#Variable)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| value | <code>\*</code> | The value of the variable that will be stored and will be typecast to the `type` set in the variable or passed along in this parameter. |
| type | <code>String</code> | The type of this variable from the list of types defined at [types](#Variable.types). |

**Example**  
```js
{
    "id": "my-var-1",
    "name": "MyFirstVariable",
    "value": "Hello World",
    "type": "string"
}
```
<a name="Version"></a>

## Version ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
**Kind**: global class  
**Extends:** <code>[PropertyBase](#new_PropertyBase_new)</code>  

* [Version](#Version) ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
    * [new Version(options)](#new_Version_new)
    * [.raw](#Version+raw) : <code>String</code>
    * [.major](#Version+major) : <code>String</code>
    * [.minor](#Version+minor) : <code>String</code>
    * [.patch](#Version+patch) : <code>String</code>
    * [.prerelease](#Version+prerelease) : <code>String</code>
    * [.build](#Version+build) : <code>String</code>
    * [.string](#Version+string) : <code>String</code>
    * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
    * [.set(value)](#Version+set)
    * [.toJSON()](#PropertyBase+toJSON)

<a name="new_Version_new"></a>

### new Version(options)
Defines a Version


| Param | Type |
| --- | --- |
| options | <code>Object</code> &#124; <code>String</code> | 

<a name="Version+raw"></a>

### version.raw : <code>String</code>
The raw URL string. If [set](#Version+set) is called with a string parameter, the string is saved here
before parsing various Version components.

**Kind**: instance property of <code>[Version](#Version)</code>  
<a name="Version+major"></a>

### version.major : <code>String</code>
**Kind**: instance property of <code>[Version](#Version)</code>  
<a name="Version+minor"></a>

### version.minor : <code>String</code>
**Kind**: instance property of <code>[Version](#Version)</code>  
<a name="Version+patch"></a>

### version.patch : <code>String</code>
**Kind**: instance property of <code>[Version](#Version)</code>  
<a name="Version+prerelease"></a>

### version.prerelease : <code>String</code>
**Kind**: instance property of <code>[Version](#Version)</code>  
<a name="Version+build"></a>

### version.build : <code>String</code>
**Kind**: instance property of <code>[Version](#Version)</code>  
<a name="Version+string"></a>

### version.string : <code>String</code>
**Kind**: instance property of <code>[Version](#Version)</code>  
<a name="PropertyBase+description"></a>

### version.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Version](#Version)</code>  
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
<a name="Version+set"></a>

### version.set(value)
Set the version value as string or object with separate components of version

**Kind**: instance method of <code>[Version](#Version)</code>  
**Draft**:   

| Param | Type |
| --- | --- |
| value | <code>object</code> &#124; <code>string</code> | 

<a name="PropertyBase+toJSON"></a>

### version.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Version](#Version)</code>  
<a name="DEFAULT_VARS"></a>

## DEFAULT_VARS : <code>Object</code>
Holds the default variables that Postman supports.

**Kind**: global variable  
