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
        * [.syncVariablesFrom(obj, [track])](#Collection+syncVariablesFrom) ⇒ <code>Object</code>
        * [.syncVariablesTo([obj])](#Collection+syncVariablesTo) ⇒ <code>Object</code>
        * [.toJSON()](#Collection+toJSON) ⇒ <code>Object</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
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
    { name: 'GET Request', request: 'https://postman-echo.com/get?auth=basic' },
    { name: 'PUT Request', request: 'https://postman-echo.com/put?auth=basic' }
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
<a name="Collection+syncVariablesFrom"></a>

### collection.syncVariablesFrom(obj, [track]) ⇒ <code>Object</code>
Using this function, one can sync the values of collection variables from a reference object.

**Kind**: instance method of <code>[Collection](#Collection)</code>  

| Param | Type |
| --- | --- |
| obj | <code>Object</code> | 
| [track] | <code>Boolean</code> | 

<a name="Collection+syncVariablesTo"></a>

### collection.syncVariablesTo([obj]) ⇒ <code>Object</code>
Transfer the variables in this scope to an object

**Kind**: instance method of <code>[Collection](#Collection)</code>  

| Param | Type |
| --- | --- |
| [obj] | <code>Object</code> | 

<a name="Collection+toJSON"></a>

### collection.toJSON() ⇒ <code>Object</code>
Convert the collection to JSON compatible plain object

**Kind**: instance method of <code>[Collection](#Collection)</code>  
**Overrides:** <code>[toJSON](#PropertyBase+toJSON)</code>  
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
<a name="PropertyBase+forEachParent"></a>

### collection.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Collection](#Collection)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### collection.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Collection](#Collection)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+meta"></a>

### collection.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Collection](#Collection)</code>  
<a name="PropertyBase+parent"></a>

### collection.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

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
        "value": "https://postman-echo.com"
    }]
}
```
<a name="Cookie"></a>

## Cookie ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
**Kind**: global class  
**Extends:** <code>[PropertyBase](#new_PropertyBase_new)</code>  

* [Cookie](#Cookie) ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
    * [new Cookie([options])](#new_Cookie_new)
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
        * [.valueOf()](#Cookie+valueOf) ⇒ <code>String</code>
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.isCookie(obj)](#Cookie.isCookie) ⇒ <code>Boolean</code>
        * [.parse(str)](#Cookie.parse) ⇒ <code>\*</code>
    * _inner_
        * [~definition](#Cookie..definition)

<a name="new_Cookie_new"></a>

### new Cookie([options])
A Postman Cookie definition that comprehensively represents an HTTP Cookie.


| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>[definition](#Cookie..definition)</code> | Pass the initial definition of the Cookie. |

**Example** *(Create a new Cookie)*  
```js
var Cookie = require('postman-collection').Cookie,
    myCookie = new Cookie({
         name: 'my-cookie-name',
         expires: '1464769543832', // UNIX timestamp, in *milliseconds*
         maxAge: '300'  // In seconds. In this case, the Cookie is valid for 5 minutes
         domain: 'something.example.com',
         path: '/',
         secure: false,
         httpOnly: true,
         session: false,
         value: 'my-cookie-value',
         extensions: [{
             key: 'Priority',
             value: 'HIGH'
         }]
    });
```
**Example** *(Parse a Cookie Header)*  
```js
var Cookie = require('postman-collection').Cookie,
    rawHeader = 'myCookie=myValue;Path=/;Expires=Sun, 04-Feb-2018 14:18:27 GMT;Secure;HttpOnly;Priority=HIGH'
    myCookie = new Cookie(rawHeader);

console.log(myCookie.toJSON());
```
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
<a name="Cookie+valueOf"></a>

### cookie.valueOf() ⇒ <code>String</code>
Get the value of this cookie

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
<a name="PropertyBase+forEachParent"></a>

### cookie.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### cookie.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### cookie.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
<a name="PropertyBase+meta"></a>

### cookie.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
<a name="PropertyBase+parent"></a>

### cookie.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
<a name="Cookie.isCookie"></a>

### Cookie.isCookie(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of PostmanCookie.

**Kind**: static method of <code>[Cookie](#Cookie)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Cookie.parse"></a>

### Cookie.parse(str) ⇒ <code>\*</code>
Cookie header parser

**Kind**: static method of <code>[Cookie](#Cookie)</code>  
**Returns**: <code>\*</code> - A plain cookie options object, use it to create a new Cookie  

| Param |
| --- |
| str | 

<a name="Cookie..definition"></a>

### Cookie~definition
The following is the object structure accepted as constructor parameter while calling `new Cookie(...)`. It is
also the structure exported when [toJSON](#PropertyBase+toJSON) or [Property#toObjectResolved](Property#toObjectResolved) is called on a
Cookie instance.

**Kind**: inner typedef of <code>[Cookie](#Cookie)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The name of the cookie. Some call it the "name". |
| value | <code>String</code> | The value stored in the Cookie |
| expires | <code>String</code> | Expires sets an expiry date for when a coo0kie gets deleted. It should either be a date object or timestamp string of date. |
| maxAge | <code>Number</code> | Max-age sets the time in seconds for when a cookie will be deleted. |
| domain | <code>String</code> | Indicates the domain(s) for which the cookie should be sent. |
| path | <code>String</code> | Limits the scope of the cookie to a specified path, e.g: "/accounts" |
| secure | <code>Boolean</code> | A secure cookie will only be sent to the server when a request is made using SSL and the HTTPS protocol. The idea that the contents of the cookie are of high value and could be potentially damaging to transmit as clear text. |
| httpOnly | <code>Boolean</code> | The idea behind HTTP-only cookies is to instruct a browser that a cookie should never be accessible via JavaScript through the document.cookie property. This feature was designed as a security measure to help prevent cross-site scripting (XSS) attacks perpetrated by stealing cookies via JavaScript. |
| hostOnly | <code>Boolean</code> | Indicates that this cookie is only valid for the given domain (and not its parent or child domains.) |
| session | <code>Boolean</code> | Indicates whether this is a Session Cookie. (A transient cookie, which is deleted at the end of an HTTP session.) |
| extensions | <code>Array</code> | Any extra attributes that are extensions to the original Cookie specification can be specified here. |
| extensions[].key | <code>String</code> | Name of the extension. |
| extensions[].value | <code>String</code> | Value of the extension |

**Example** *(JSON definition of an example collection)*  
```js
{
    key: 'my-cookie-name',
    expires: '1464769543832', // UNIX timestamp, in *milliseconds*
    maxAge: '300'  // In seconds. In this case, the Cookie is valid for 5 minutes
    domain: 'something.example.com',
    path: '/',
    secure: false,
    httpOnly: true,
    session: false,
    value: 'my-cookie-value',
    extensions: [{
        key: 'Priority',
        value: 'HIGH'
    }]
}
```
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

**Kind**: static enum of <code>[Description](#Description)</code>  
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

<a name="PropertyList+clear"></a>

### eventList.clear()
Removes all items in the list

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+populate"></a>

### eventList.populate(items)
Load one or more items

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+repopulate"></a>

### eventList.repopulate(items)
Clears the list and adds new items.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+all"></a>

### eventList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+one"></a>

### eventList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference. If multiple values are allowed, the last value is returned.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+get"></a>

### eventList.get(key) ⇒ <code>PropertyList.Type</code>
Get the value of an item in this list. This is similar to [PropertyList.one](PropertyList.one) barring the fact that it
returns the value of the underlying type of the list content instead of the item itself.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| key | <code>String</code> &#124; <code>function</code> | 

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

<a name="PropertyList+toObject"></a>

### eventList.toObject() ⇒ <code>Object</code>
Converts a list of Properties into an object where key is `_postman_propertyIndexKey` and value is determined
by the `valueOf` function

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+toString"></a>

### eventList.toString() ⇒ <code>String</code>
Adds ability to convert a list to a string provided it's underlying format has unparse function defined

**Kind**: instance method of <code>[EventList](#EventList)</code>  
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
        * [.update(definition)](#Event+update)
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _inner_
        * [~definition](#Event..definition)

<a name="new_Event_new"></a>

### new Event(definition)
A Postman event definition that refers to an event to be listened to and a script reference or definition to be
executed.


| Param | Type | Description |
| --- | --- | --- |
| definition | <code>[definition](#Event..definition)</code> | Pass the initial definition of the event as the options parameter. |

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

### event.update(definition)
Update an event

**Kind**: instance method of <code>[Event](#Event)</code>  

| Param | Type |
| --- | --- |
| definition | <code>[definition](#Event..definition)</code> | 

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
<a name="PropertyBase+forEachParent"></a>

### event.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Event](#Event)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### event.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Event](#Event)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### event.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Event](#Event)</code>  
<a name="PropertyBase+meta"></a>

### event.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Event](#Event)</code>  
<a name="PropertyBase+parent"></a>

### event.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Event](#Event)</code>  
<a name="Event..definition"></a>

### Event~definition
**Kind**: inner typedef of <code>[Event](#Event)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| listen | <code>String</code> | The event-name that this script will be called for. Usually either "test" or "prerequest" |
| script | <code>[Script](#Script)</code> &#124; <code>String</code> | A [Script](#Script) instance that will be executed on this event. In case of a string, a new [Script](#Script) is created. |

**Example** *(Constructing an event)*  
```js
var Event = require('postman-collection').Event,
    rawEvent = {
        listen: 'test',
        script: 'tests["response code is 401"] = responseCode.code === 401'
    },
    myEvent;
myEvent = new Event(rawEvent);
```
<a name="FormParam"></a>

## FormParam
**Kind**: global class  

* [FormParam](#FormParam)
    * [new FormParam(options)](#new_FormParam_new)
    * _instance_
        * [.toString()](#FormParam+toString) ⇒ <code>String</code>
    * _static_
        * [.parse](#FormParam.parse) ⇒ <code>Array</code>
    * _inner_
        * [~definition](#FormParam..definition)

<a name="new_FormParam_new"></a>

### new FormParam(options)
Represents a Form Data parameter, which can exist in request body.


| Param | Type | Description |
| --- | --- | --- |
| options | <code>[definition](#FormParam..definition)</code> | Pass the initial definition of the form data parameter. |

<a name="FormParam+toString"></a>

### formParam.toString() ⇒ <code>String</code>
Converts the FormParameter to a single param string

**Kind**: instance method of <code>[FormParam](#FormParam)</code>  
<a name="FormParam.parse"></a>

### FormParam.parse ⇒ <code>Array</code>
Parse a form data string into an array of objects, where each object contains a key and a value.

**Kind**: static property of <code>[FormParam](#FormParam)</code>  
**Todo**

- [ ] implement this, not implemented yet.


| Param | Type |
| --- | --- |
| formdata | <code>String</code> | 

<a name="FormParam..definition"></a>

### FormParam~definition
**Kind**: inner typedef of <code>[FormParam](#FormParam)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The name ("key") of the form data parameter. |
| value | <code>String</code> | The value of the parameter. |

<a name="HeaderList"></a>

## HeaderList ⇐ <code>[PropertyList](#PropertyList)</code>
**Kind**: global class  
**Extends:** <code>[PropertyList](#PropertyList)</code>  

* [HeaderList](#HeaderList) ⇐ <code>[PropertyList](#PropertyList)</code>
    * [new HeaderList()](#new_HeaderList_new)
    * _instance_
        * [.contentSize()](#HeaderList+contentSize) ⇒ <code>Number</code>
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
        * [.isHeaderList(obj)](#HeaderList.isHeaderList) ⇒ <code>Boolean</code>

<a name="new_HeaderList_new"></a>

### new HeaderList()
Contains a list of header elements

<a name="HeaderList+contentSize"></a>

### headerList.contentSize() ⇒ <code>Number</code>
Gets size of a list of headers excluding standard header prefix.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+insert"></a>

### headerList.insert(item, [before])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index before the reference member.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [before] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+insertAfter"></a>

### headerList.insertAfter(item, [after])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index after the reference member.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [after] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+append"></a>

### headerList.append(item)
Adds or moves an item to the end of this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+prepend"></a>

### headerList.prepend(item)
Adds or moves an item to the beginning of this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+add"></a>

### headerList.add(item)
Add an item or item definition to this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
**Todo**

- [ ] - remove item from original parent if already it has a parent
- validate that the original parent's constructor matches this parent's constructor


| Param | Type |
| --- | --- |
| item | <code>Object</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+remove"></a>

### headerList.remove(predicate, context)
Removes all elements from the PropertyList for which the predicate returns truthy.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| predicate | <code>function</code> &#124; <code>String</code> &#124; <code>Type</code> |  |
| context | <code>Object</code> | Optional context to bind the predicate to. |

<a name="PropertyList+clear"></a>

### headerList.clear()
Removes all items in the list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+populate"></a>

### headerList.populate(items)
Load one or more items

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+repopulate"></a>

### headerList.repopulate(items)
Clears the list and adds new items.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+all"></a>

### headerList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+one"></a>

### headerList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference. If multiple values are allowed, the last value is returned.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+get"></a>

### headerList.get(key) ⇒ <code>PropertyList.Type</code>
Get the value of an item in this list. This is similar to [PropertyList.one](PropertyList.one) barring the fact that it
returns the value of the underlying type of the list content instead of the item itself.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| key | <code>String</code> &#124; <code>function</code> | 

<a name="PropertyList+each"></a>

### headerList.each()
Iterate on each item of this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+filter"></a>

### headerList.filter(rule)
**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 

<a name="PropertyList+find"></a>

### headerList.find(rule, [context]) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
Find an item within the item group

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+map"></a>

### headerList.map(iterator, context)
Iterates over the property list.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| iterator | <code>function</code> | Function to call on each item. |
| context |  | Optional context, defaults to the PropertyList itself. |

<a name="PropertyList+count"></a>

### headerList.count() ⇒ <code>Number</code>
Returns the length of the PropertyList

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+idx"></a>

### headerList.idx(index) ⇒ <code>PropertyList.Type</code>
Get a member of this list by it's index

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| index | <code>Number</code> | 

<a name="PropertyList+indexOf"></a>

### headerList.indexOf(item) ⇒ <code>Number</code>
Find the index of an item in this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>Object</code> | 

<a name="PropertyList+has"></a>

### headerList.has(item) ⇒ <code>Boolean</code>
Check whether an item exists in this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+eachParent"></a>

### headerList.eachParent(iterator, [context])
Iterates over all parents of the property list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| iterator | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+toObject"></a>

### headerList.toObject() ⇒ <code>Object</code>
Converts a list of Properties into an object where key is `_postman_propertyIndexKey` and value is determined
by the `valueOf` function

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+toString"></a>

### headerList.toString() ⇒ <code>String</code>
Adds ability to convert a list to a string provided it's underlying format has unparse function defined

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="HeaderList.isHeaderList"></a>

### HeaderList.isHeaderList(obj) ⇒ <code>Boolean</code>
Checks if the given object is a HeaderList

**Kind**: static method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Header"></a>

## Header ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Header](#Header) ⇐ <code>[Property](#Property)</code>
    * [new Header([value], [name])](#new_Header_new)
    * _instance_
        * [.key](#Header+key) : <code>String</code>
        * [.value](#Header+value) : <code>String</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.toString()](#Header+toString) ⇒ <code>String</code>
        * [.valueOf()](#Header+valueOf) ⇒ <code>String</code>
        * [.update(options)](#Header+update)
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.parse(headerString)](#Header.parse) ⇒ <code>Array</code>
        * [.parseSingle(header)](#Header.parseSingle) ⇒ <code>Object</code>
        * [.unparse(headers, [separator])](#Header.unparse) ⇒ <code>string</code>
        * [.unparseSingle(header)](#Header.unparseSingle) ⇒ <code>String</code>
        * [.isHeader(obj)](#Header.isHeader) ⇒ <code>Boolean</code>
        * [.create([value], [name])](#Header.create) ⇒ <code>[Header](#Header)</code>
    * _inner_
        * [~definition](#Header..definition)

<a name="new_Header_new"></a>

### new Header([value], [name])
Represents an HTTP header, for requests or for responses.


| Param | Type | Description |
| --- | --- | --- |
| [value] | <code>[definition](#Header..definition)</code> &#124; <code>String</code> | Pass the header definition as an object or the value of the header. If the value is passed as a string, it should either be in `name:value` format or the second "name" parameter should be used to pass the name as string |
| [name] | <code>String</code> | optional override the header name or use when the first parameter is the header value as string. |

**Example** *(Parse a string of headers into an array of Header objects)*  
```js
var Header = require('postman-collection').Header,
    headerString = 'Content-Type: application/json\nUser-Agent: MyClientLibrary/2.0\n';

var rawHeaders = Header.parse(headerString);
console.log(rawHeaders); // [{ 'Content-Type': 'application/json', 'User-Agent': 'MyClientLibrary/2.0' }]

var headers = rawHeaders.map(function (h) {
    return new Header(h);
});

assert headerString === Header.unparse(headers);
```
<a name="Header+key"></a>

### header.key : <code>String</code>
The header Key

**Kind**: instance property of <code>[Header](#Header)</code>  
<a name="Header+value"></a>

### header.value : <code>String</code>
The header value

**Kind**: instance property of <code>[Header](#Header)</code>  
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
**Overrides:** <code>[disabled](#Property+disabled)</code>  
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
<a name="Header+valueOf"></a>

### header.valueOf() ⇒ <code>String</code>
Return the value of this header

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="Header+update"></a>

### header.update(options)
Assigns the given properties to the Header

**Kind**: instance method of <code>[Header](#Header)</code>  

| Param |
| --- |
| options | 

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
<a name="PropertyBase+forEachParent"></a>

### header.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Header](#Header)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### header.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Header](#Header)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### header.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="PropertyBase+meta"></a>

### header.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="PropertyBase+parent"></a>

### header.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="Header.parse"></a>

### Header.parse(headerString) ⇒ <code>Array</code>
Parses a multi line header string into an array of [definition](#Header..definition).

**Kind**: static method of <code>[Header](#Header)</code>  

| Param |
| --- |
| headerString | 

<a name="Header.parseSingle"></a>

### Header.parseSingle(header) ⇒ <code>Object</code>
Parses a single Header.

**Kind**: static method of <code>[Header](#Header)</code>  

| Param | Type |
| --- | --- |
| header | <code>String</code> | 

<a name="Header.unparse"></a>

### Header.unparse(headers, [separator]) ⇒ <code>string</code>
Stringifies an Array or [PropertyList](#PropertyList) of Headers into a single string.

**Kind**: static method of <code>[Header](#Header)</code>  

| Param | Type | Description |
| --- | --- | --- |
| headers | <code>Array</code> &#124; <code>[PropertyList.&lt;Header&gt;](#Header)</code> |  |
| [separator] | <code>String</code> | Specify a string for separating each header, by default, '\n', but sometimes, it might be more useful to use a carriage return ('\r\n') |

<a name="Header.unparseSingle"></a>

### Header.unparseSingle(header) ⇒ <code>String</code>
Unparses a single Header.

**Kind**: static method of <code>[Header](#Header)</code>  

| Param | Type |
| --- | --- |
| header | <code>String</code> | 

<a name="Header.isHeader"></a>

### Header.isHeader(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of PostmanHeader.

**Kind**: static method of <code>[Header](#Header)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Header.create"></a>

### Header.create([value], [name]) ⇒ <code>[Header](#Header)</code>
Create a new header instance

**Kind**: static method of <code>[Header](#Header)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [value] | <code>[definition](#Header..definition)</code> &#124; <code>String</code> | Pass the header definition as an object or the value of the header. If the value is passed as a string, it should either be in `name:value` format or the second "name" parameter should be used to pass the name as string |
| [name] | <code>String</code> | optional override the header name or use when the first parameter is the header value as string. |

<a name="Header..definition"></a>

### Header~definition
**Kind**: inner typedef of <code>[Header](#Header)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The Header name (e.g: 'Content-Type') |
| value | <code>String</code> | The value of the header. |

**Example**  
```js
Create a header
var Header = require('postman-collection').Header,
    header = new Header({
        key: 'Content-Type',
        value: 'application/xml'
    });

console.log(header.toString()) // prints the string representation of the Header.
```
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
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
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
    { name: 'GET Request', request: 'https://postman-echo.com/get?auth=basic' },
    { name: 'PUT Request', request: 'https://postman-echo.com/put?auth=basic' }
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
<a name="PropertyBase+forEachParent"></a>

### itemGroup.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### itemGroup.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### itemGroup.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  
<a name="PropertyBase+meta"></a>

### itemGroup.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  
<a name="PropertyBase+parent"></a>

### itemGroup.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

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
| auth | <code>[Array.&lt;definition&gt;](#RequestAuth..definition)</code> | 
| event | <code>[Array.&lt;definition&gt;](#Event..definition)</code> | 

**Example**  
```js
{
    "name": "Echo Get Requests",
    "id": "echo-get-requests",
    "item": [{
        "request": "https://postman-echo.com/get"
    }, {
        "request": "https://postman-echo.com/headers"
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
        * [.getAuth()](#Item+getAuth)
        * [.getEvents(name)](#Item+getEvents) ⇒ <code>[Array.&lt;Event&gt;](#Event)</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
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
        "url": 'https://postman-echo.com/get",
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
            "url": 'https://postman-echo.com/get",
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
<a name="Item+getAuth"></a>

### item.getAuth()
Fetches applicable AuthType from the current item.

returns {RequestAuthBase|undefined}

**Kind**: instance method of <code>[Item](#Item)</code>  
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
<a name="PropertyBase+forEachParent"></a>

### item.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Item](#Item)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### item.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Item](#Item)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### item.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Item](#Item)</code>  
<a name="PropertyBase+meta"></a>

### item.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Item](#Item)</code>  
<a name="PropertyBase+parent"></a>

### item.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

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
| request | <code>[definition](#Request..definition)</code> | A request represents an HTTP request. If a string, the string is assumed to be the request URL and the method is assumed to be 'GET'. |
| responses | <code>[Array.&lt;definition&gt;](#Response..definition)</code> | Sample responses for this request can be stored along with the item definition. |
| events | <code>[Array.&lt;definition&gt;](#Event..definition)</code> | Postman allows you to configure scripts to run when specific events occur. These scripts are stored here, and can be referenced in the collection by their id. |

**Example**  
```js
{
    "name": "Get Headers from Echo",
    "id": "my-request-1",
    "description": "Makes a GET call to echo service and returns the client headers that were sent",

    "request": {
        "url": "https://postman-echo.com/headers",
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

<a name="PropertyList+clear"></a>

### propertyList.clear()
Removes all items in the list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+populate"></a>

### propertyList.populate(items)
Load one or more items

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+repopulate"></a>

### propertyList.repopulate(items)
Clears the list and adds new items.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+all"></a>

### propertyList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+one"></a>

### propertyList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference. If multiple values are allowed, the last value is returned.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+get"></a>

### propertyList.get(key) ⇒ <code>PropertyList.Type</code>
Get the value of an item in this list. This is similar to [PropertyList.one](PropertyList.one) barring the fact that it
returns the value of the underlying type of the list content instead of the item itself.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| key | <code>String</code> &#124; <code>function</code> | 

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

<a name="PropertyList+toObject"></a>

### propertyList.toObject() ⇒ <code>Object</code>
Converts a list of Properties into an object where key is `_postman_propertyIndexKey` and value is determined
by the `valueOf` function

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+toString"></a>

### propertyList.toString() ⇒ <code>String</code>
Adds ability to convert a list to a string provided it's underlying format has unparse function defined

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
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
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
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
<a name="PropertyBase+forEachParent"></a>

### property.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Property](#Property)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### property.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Property](#Property)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### property.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Property](#Property)</code>  
<a name="PropertyBase+meta"></a>

### property.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Property](#Property)</code>  
<a name="PropertyBase+parent"></a>

### property.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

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

<a name="ProxyConfigList"></a>

## ProxyConfigList ⇐ <code>[PropertyList](#PropertyList)</code>
**Kind**: global class  
**Extends:** <code>[PropertyList](#PropertyList)</code>  

* [ProxyConfigList](#ProxyConfigList) ⇐ <code>[PropertyList](#PropertyList)</code>
    * [new ProxyConfigList(populate)](#new_ProxyConfigList_new)
    * _instance_
        * [.resolve([url])](#ProxyConfigList+resolve) ⇒ <code>[definition](#ProxyConfig..definition)</code>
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
        * [.isProxyConfigList(obj)](#ProxyConfigList.isProxyConfigList) ⇒ <code>Boolean</code>

<a name="new_ProxyConfigList_new"></a>

### new ProxyConfigList(populate)

| Param | Type | Description |
| --- | --- | --- |
| populate | <code>Array</code> | The list of proxy objects |

**Example** *(Create a new ProxyConfigList)*  
```js
var ProxyConfigList = require('postman-collection').ProxyConfigList,
    myProxyConfig = new ProxyConfigList({}, [
             {match: 'https://example.com/*',server: 'https://proxy.com',tunnel: true},
             {match: 'https://example2.com/*',server: 'http://proxy2.com'},
         ]);
```
<a name="ProxyConfigList+resolve"></a>

### proxyConfigList.resolve([url]) ⇒ <code>[definition](#ProxyConfig..definition)</code>
Matches and gets the proxy config for the particular url

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
**Returns**: <code>[definition](#ProxyConfig..definition)</code> - The matched proxyConfig object  

| Param | Type | Description |
| --- | --- | --- |
| [url] | <code>String</code> | The url for which the proxy config needs to be fetched |

<a name="PropertyList+insert"></a>

### proxyConfigList.insert(item, [before])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index before the reference member.

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [before] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+insertAfter"></a>

### proxyConfigList.insertAfter(item, [after])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index after the reference member.

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [after] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+append"></a>

### proxyConfigList.append(item)
Adds or moves an item to the end of this list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+prepend"></a>

### proxyConfigList.prepend(item)
Adds or moves an item to the beginning of this list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+add"></a>

### proxyConfigList.add(item)
Add an item or item definition to this list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
**Todo**

- [ ] - remove item from original parent if already it has a parent
- validate that the original parent's constructor matches this parent's constructor


| Param | Type |
| --- | --- |
| item | <code>Object</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+remove"></a>

### proxyConfigList.remove(predicate, context)
Removes all elements from the PropertyList for which the predicate returns truthy.

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| predicate | <code>function</code> &#124; <code>String</code> &#124; <code>Type</code> |  |
| context | <code>Object</code> | Optional context to bind the predicate to. |

<a name="PropertyList+clear"></a>

### proxyConfigList.clear()
Removes all items in the list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
<a name="PropertyList+populate"></a>

### proxyConfigList.populate(items)
Load one or more items

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+repopulate"></a>

### proxyConfigList.repopulate(items)
Clears the list and adds new items.

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+all"></a>

### proxyConfigList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
<a name="PropertyList+one"></a>

### proxyConfigList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference. If multiple values are allowed, the last value is returned.

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+get"></a>

### proxyConfigList.get(key) ⇒ <code>PropertyList.Type</code>
Get the value of an item in this list. This is similar to [PropertyList.one](PropertyList.one) barring the fact that it
returns the value of the underlying type of the list content instead of the item itself.

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| key | <code>String</code> &#124; <code>function</code> | 

<a name="PropertyList+each"></a>

### proxyConfigList.each()
Iterate on each item of this list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
<a name="PropertyList+filter"></a>

### proxyConfigList.filter(rule)
**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 

<a name="PropertyList+find"></a>

### proxyConfigList.find(rule, [context]) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
Find an item within the item group

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+map"></a>

### proxyConfigList.map(iterator, context)
Iterates over the property list.

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| iterator | <code>function</code> | Function to call on each item. |
| context |  | Optional context, defaults to the PropertyList itself. |

<a name="PropertyList+count"></a>

### proxyConfigList.count() ⇒ <code>Number</code>
Returns the length of the PropertyList

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
<a name="PropertyList+idx"></a>

### proxyConfigList.idx(index) ⇒ <code>PropertyList.Type</code>
Get a member of this list by it's index

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| index | <code>Number</code> | 

<a name="PropertyList+indexOf"></a>

### proxyConfigList.indexOf(item) ⇒ <code>Number</code>
Find the index of an item in this list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>Object</code> | 

<a name="PropertyList+has"></a>

### proxyConfigList.has(item) ⇒ <code>Boolean</code>
Check whether an item exists in this list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+eachParent"></a>

### proxyConfigList.eachParent(iterator, [context])
Iterates over all parents of the property list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| iterator | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+toObject"></a>

### proxyConfigList.toObject() ⇒ <code>Object</code>
Converts a list of Properties into an object where key is `_postman_propertyIndexKey` and value is determined
by the `valueOf` function

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
<a name="PropertyList+toString"></a>

### proxyConfigList.toString() ⇒ <code>String</code>
Adds ability to convert a list to a string provided it's underlying format has unparse function defined

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
<a name="ProxyConfigList.isProxyConfigList"></a>

### ProxyConfigList.isProxyConfigList(obj) ⇒ <code>Boolean</code>
Checks whether an object is a ProxyConfigList

**Kind**: static method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="ProxyConfig"></a>

## ProxyConfig ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [ProxyConfig](#ProxyConfig) ⇐ <code>[Property](#Property)</code>
    * [new ProxyConfig([options])](#new_ProxyConfig_new)
    * _instance_
        * [.match](#ProxyConfig+match) : <code>String</code>
        * [.server](#ProxyConfig+server) : <code>[Url](#Url)</code>
        * [.tunnel](#ProxyConfig+tunnel) : <code>Boolean</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.update(options)](#ProxyConfig+update)
        * [.test([urlStr])](#ProxyConfig+test)
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.isProxyConfig(obj)](#ProxyConfig.isProxyConfig) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#ProxyConfig..definition)

<a name="new_ProxyConfig_new"></a>

### new ProxyConfig([options])
A ProxyConfig definition that represents the proxy configuration for an url match.

Properties can then use the `.toObjectResolved` function to procure an object representation of the property with
all the variable references replaced by corresponding values.


| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>[definition](#ProxyConfig..definition)</code> | Specifies object with props matches, server and tunnel. |

**Example** *(Create a new ProxyConfig)*  
```js
var ProxyConfig = require('postman-collection').ProxyConfig,
    myProxyConfig = new ProxyConfig({
         match: 'https://example*',
         server: 'https://proxy.com',
         tunnel: true,
         disabled: false
    });
```
<a name="ProxyConfig+match"></a>

### proxyConfig.match : <code>String</code>
The url mach for which the proxy has been associated with.

**Kind**: instance property of <code>[ProxyConfig](#ProxyConfig)</code>  
<a name="ProxyConfig+server"></a>

### proxyConfig.server : <code>[Url](#Url)</code>
The server url or the proxy url.

**Kind**: instance property of <code>[ProxyConfig](#ProxyConfig)</code>  
<a name="ProxyConfig+tunnel"></a>

### proxyConfig.tunnel : <code>Boolean</code>
This represents whether the tunneling needs to done while proxying this request.

**Kind**: instance property of <code>[ProxyConfig](#ProxyConfig)</code>  
<a name="Property+id"></a>

### proxyConfig.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[ProxyConfig](#ProxyConfig)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### proxyConfig.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[ProxyConfig](#ProxyConfig)</code>  
<a name="Property+disabled"></a>

### proxyConfig.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[ProxyConfig](#ProxyConfig)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### proxyConfig.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[ProxyConfig](#ProxyConfig)</code>  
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
<a name="ProxyConfig+update"></a>

### proxyConfig.update(options)
Updates the properties of the proxy object based on the options provided.

**Kind**: instance method of <code>[ProxyConfig](#ProxyConfig)</code>  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>[definition](#ProxyConfig..definition)</code> | The proxy object structure. |

<a name="ProxyConfig+test"></a>

### proxyConfig.test([urlStr])
Tests the url string with the match provided.
Follows the https://developer.chrome.com/extensions/match_patterns pattern for pattern validation and matching

**Kind**: instance method of <code>[ProxyConfig](#ProxyConfig)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [urlStr] | <code>String</code> | The url string for which the proxy match needs to be done. |

<a name="Property+describe"></a>

### proxyConfig.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[ProxyConfig](#ProxyConfig)</code>  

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

### proxyConfig.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[ProxyConfig](#ProxyConfig)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### proxyConfig.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[ProxyConfig](#ProxyConfig)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### proxyConfig.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[ProxyConfig](#ProxyConfig)</code>  
<a name="PropertyBase+meta"></a>

### proxyConfig.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[ProxyConfig](#ProxyConfig)</code>  
<a name="PropertyBase+parent"></a>

### proxyConfig.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[ProxyConfig](#ProxyConfig)</code>  
<a name="ProxyConfig.isProxyConfig"></a>

### ProxyConfig.isProxyConfig(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of PostmanItem.

**Kind**: static method of <code>[ProxyConfig](#ProxyConfig)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="ProxyConfig..definition"></a>

### ProxyConfig~definition
The following is the object structure accepted as constructor parameter while calling `new ProxyConfig(...)`. It is
also the structure exported when [toJSON](#PropertyBase+toJSON) or [Property#toObjectResolved](Property#toObjectResolved) is called on a
Proxy instance.

**Kind**: inner typedef of <code>[ProxyConfig](#ProxyConfig)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| url | <code>String</code> | <code>*</code> | The match for which the proxy needs to be configured. `*` represents select all. |
| server | <code>[Url](#Url)</code> | <code>new Url()</code> | The proxy server url. |
| tunnel | <code>Boolean</code> | <code>false</code> | The tunneling option for the proxy request. |
| disabled | <code>Boolean</code> | <code>false</code> | To override the proxy for the particiular url, you need to provide true. |

**Example** *(JSON definition of an example proxy object)*  
```js
{
    match: 'https://example.com/*',
    server: 'https://proxy.com',
    tunnel: true,
    disabled: false
}
```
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
        * [.update(param)](#QueryParam+update)
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.parse(query)](#QueryParam.parse) ⇒ <code>Array</code>
        * [.parseSingle(param)](#QueryParam.parseSingle) ⇒ <code>Object</code>
        * [.unparse(params, [options])](#QueryParam.unparse) ⇒ <code>string</code>
        * [.unparseSingle(obj)](#QueryParam.unparseSingle) ⇒ <code>String</code>
    * _inner_
        * [~definition](#QueryParam..definition)

<a name="new_QueryParam_new"></a>

### new QueryParam(options)
Represents a URL query parameter, which can exist in request URL or POST data.


| Param | Type | Description |
| --- | --- | --- |
| options | <code>[definition](#FormParam..definition)</code> &#124; <code>String</code> | Pass the initial definition of the query parameter. In case of string, the query parameter is parsed using [parseSingle](#QueryParam.parseSingle). |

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
<a name="QueryParam+update"></a>

### queryParam.update(param)
Updates the key and value of the query parameter

**Kind**: instance method of <code>[QueryParam](#QueryParam)</code>  

| Param | Type |
| --- | --- |
| param | <code>String</code> &#124; <code>Object</code> | 
| param.key | <code>String</code> | 
| [param.value] | <code>String</code> | 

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
<a name="PropertyBase+forEachParent"></a>

### queryParam.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[QueryParam](#QueryParam)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### queryParam.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[QueryParam](#QueryParam)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### queryParam.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[QueryParam](#QueryParam)</code>  
<a name="PropertyBase+meta"></a>

### queryParam.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[QueryParam](#QueryParam)</code>  
<a name="PropertyBase+parent"></a>

### queryParam.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[QueryParam](#QueryParam)</code>  
<a name="QueryParam.parse"></a>

### QueryParam.parse(query) ⇒ <code>Array</code>
Parse a query string into an array of objects, where each object contains a key and a value.

**Kind**: static method of <code>[QueryParam](#QueryParam)</code>  

| Param | Type |
| --- | --- |
| query | <code>String</code> | 

<a name="QueryParam.parseSingle"></a>

### QueryParam.parseSingle(param) ⇒ <code>Object</code>
Parses a single query parameter.

**Kind**: static method of <code>[QueryParam](#QueryParam)</code>  

| Param |
| --- |
| param | 

<a name="QueryParam.unparse"></a>

### QueryParam.unparse(params, [options]) ⇒ <code>string</code>
Create a query string from array of parameters (or object of key-values). This function ensures that
the double braces "{{" and "}}" are not URL-encoded on unparsing, which allows for variable-substitution.

**Kind**: static method of <code>[QueryParam](#QueryParam)</code>  

| Param | Type | Description |
| --- | --- | --- |
| params |  |  |
| [options] | <code>Object</code> |  |
| options.encode | <code>Boolean</code> | Enables URL encoding of the parameters |

<a name="QueryParam.unparseSingle"></a>

### QueryParam.unparseSingle(obj) ⇒ <code>String</code>
Takes a query param and converts to string

**Kind**: static method of <code>[QueryParam](#QueryParam)</code>  

| Param | Type |
| --- | --- |
| obj | <code>Object</code> | 

<a name="QueryParam..definition"></a>

### QueryParam~definition
**Kind**: inner typedef of <code>[QueryParam](#QueryParam)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The name ("key") of the query parameter. |
| value | <code>String</code> | The value of the parameter. |

<a name="RequestAuthBase"></a>

## RequestAuthBase ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
**Kind**: global class  
**Extends:** <code>[PropertyBase](#new_PropertyBase_new)</code>  

* [RequestAuthBase](#RequestAuthBase) ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
    * [new RequestAuthBase(state)](#new_RequestAuthBase_new)
    * _instance_
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [._postman_propertyName](#RequestAuthBase._postman_propertyName) : <code>String</code>

<a name="new_RequestAuthBase_new"></a>

### new RequestAuthBase(state)
A Postman Request Auth State, which is in charge of holding the intermediate parameters for
the supported auth mechanisms.


| Param | Type |
| --- | --- |
| state | <code>Object</code> | 

<a name="PropertyBase+description"></a>

### requestAuthBase.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[RequestAuthBase](#RequestAuthBase)</code>  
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
<a name="PropertyBase+forEachParent"></a>

### requestAuthBase.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[RequestAuthBase](#RequestAuthBase)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### requestAuthBase.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[RequestAuthBase](#RequestAuthBase)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### requestAuthBase.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[RequestAuthBase](#RequestAuthBase)</code>  
<a name="PropertyBase+meta"></a>

### requestAuthBase.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[RequestAuthBase](#RequestAuthBase)</code>  
<a name="PropertyBase+parent"></a>

### requestAuthBase.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[RequestAuthBase](#RequestAuthBase)</code>  
<a name="RequestAuthBase._postman_propertyName"></a>

### RequestAuthBase._postman_propertyName : <code>String</code>
**Kind**: static property of <code>[RequestAuthBase](#RequestAuthBase)</code>  
<a name="RequestAuth"></a>

## RequestAuth ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [RequestAuth](#RequestAuth) ⇐ <code>[Property](#Property)</code>
    * [new RequestAuth(options)](#new_RequestAuth_new)
    * _instance_
        * [.type](#RequestAuth+type) : <code>String</code> &#124; <code>undefined</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.update(options, [type])](#RequestAuth+update)
        * [.use(type)](#RequestAuth+use)
        * [.current()](#RequestAuth+current) ⇒ <code>[RequestAuthBase](#RequestAuthBase)</code> &#124; <code>undefined</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.AuthTypes](#RequestAuth.AuthTypes) : <code>enum</code>
        * [.authorize(request)](#RequestAuth.authorize)
    * _inner_
        * [~definition](#RequestAuth..definition)

<a name="new_RequestAuth_new"></a>

### new RequestAuth(options)
A Postman Auth definition that comprehensively represents different types of auth mechanisms available.


| Param | Type | Description |
| --- | --- | --- |
| options | <code>[definition](#RequestAuth..definition)</code> | Pass the initial definition of the Auth. |

<a name="RequestAuth+type"></a>

### requestAuth.type : <code>String</code> &#124; <code>undefined</code>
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

<a name="RequestAuth+current"></a>

### requestAuth.current() ⇒ <code>[RequestAuthBase](#RequestAuthBase)</code> &#124; <code>undefined</code>
Fetches the currently selected AuthType.

**Kind**: instance method of <code>[RequestAuth](#RequestAuth)</code>  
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
<a name="PropertyBase+forEachParent"></a>

### requestAuth.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[RequestAuth](#RequestAuth)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### requestAuth.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[RequestAuth](#RequestAuth)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### requestAuth.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[RequestAuth](#RequestAuth)</code>  
<a name="PropertyBase+meta"></a>

### requestAuth.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[RequestAuth](#RequestAuth)</code>  
<a name="PropertyBase+parent"></a>

### requestAuth.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[RequestAuth](#RequestAuth)</code>  
<a name="RequestAuth.AuthTypes"></a>

### RequestAuth.AuthTypes : <code>enum</code>
Enum for all the Auth types

**Kind**: static enum of <code>[RequestAuth](#RequestAuth)</code>  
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

<a name="RequestAuth..definition"></a>

### RequestAuth~definition
**Kind**: inner typedef of <code>[RequestAuth](#RequestAuth)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| type | <code>String</code> | The Auth type to use. Check the names in [AuthTypes](AuthTypes) |
| awsv4 | <code>Object</code> | Parameters for the AWS Auth |
| awsv4.accessKey | <code>String</code> | The AWS Access Key ID |
| awsv4.secretKey | <code>String</code> | The AWS Secret Access Key |
| awsv4.region | <code>String</code> | The AWS Region (e.g: us-east-1, eu-west-2, etc) |
| awsv4.service | <code>String</code> | The AWS service name (also sometimes called AWS Service Namespace). E.g: 's3', 'execute-api', etc. More: http://docs.aws.amazon.com/general/latest/gr/aws-arns-and-namespaces.html#genref-aws-service-namespaces |
| basic | <code>Object</code> | Parameters for Basic Auth |
| basic.username | <code>String</code> |  |
| basic.password | <code>String</code> |  |
| digest | <code>Object</code> | Parameters for Digest Auth |
| digest.username | <code>String</code> |  |
| digest.realm | <code>String</code> |  |
| digest.password | <code>String</code> |  |
| digest.nonce | <code>String</code> |  |
| digest.nonceCount | <code>String</code> |  |
| digest.algorithm | <code>String</code> |  |
| digest.qop | <code>String</code> |  |
| digest.clientNonce | <code>String</code> |  |
| digest.opaque | <code>String</code> |  |
| hawk | <code>Object</code> | Parameters for Hawk Auth |
| hawk.hawkauthId | <code>String</code> |  |
| hawk.hawkauthKey | <code>String</code> |  |
| hawk.hawkalgorithm | <code>String</code> |  |
| hawk.hawkuser | <code>String</code> |  |
| hawk.hawknonce | <code>String</code> |  |
| hawk.hawkextraData | <code>String</code> |  |
| hawk.hawkappId | <code>String</code> |  |
| hawk.hawkdelegation | <code>String</code> |  |
| hawk.hawktimestamp | <code>String</code> |  |
| oauth1 | <code>Object</code> | Parameters for OAuth1 |
| oauth1.oauthConsumerKey | <code>String</code> |  |
| oauth1.oauthToken | <code>String</code> |  |
| oauth1.oauthSignatureMethod | <code>String</code> |  |
| oauth1.oauthTimestamp | <code>String</code> |  |
| oauth1.oauthNonce | <code>String</code> |  |
| oauth1.oauthVersion | <code>String</code> |  |
| oauth1.oauthSignature | <code>String</code> |  |
| oauth2 | <code>Object</code> | Parameters for OAuth2 |
| oauth2.addTokenTo | <code>String</code> |  |
| oauth2.callBackUrl | <code>String</code> |  |
| oauth2.authUrl | <code>String</code> |  |
| oauth2.accessTokenUrl | <code>String</code> |  |
| oauth2.clientId | <code>String</code> |  |
| oauth2.clientSecret | <code>String</code> |  |
| oauth2.scope | <code>String</code> |  |
| oauth2.requestAccessTokenLocally | <code>String</code> |  |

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
        * [.file](#RequestBody+file)
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.update(options)](#RequestBody+update)
        * [.toString()](#RequestBody+toString) ⇒ <code>\*</code>
        * [.isEmpty()](#RequestBody+isEmpty) ⇒ <code>Boolean</code>
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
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
<a name="RequestBody+file"></a>

### requestBody.file
Holds a reference to a file which should be read as the RequestBody. It can be a file path (when used
with Node) or a unique ID (when used with the browser).

**Kind**: instance property of <code>[RequestBody](#RequestBody)</code>  
**Note**: The reference stored here should be resolved by a resolver function (which should be provided to
the Postman Runtime).  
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

<a name="RequestBody+toString"></a>

### requestBody.toString() ⇒ <code>\*</code>
Stringifies and returns the request body.

**Kind**: instance method of <code>[RequestBody](#RequestBody)</code>  
**Note**: FormData is not supported yet.  
<a name="RequestBody+isEmpty"></a>

### requestBody.isEmpty() ⇒ <code>Boolean</code>
If the request body is set to a mode, but does not contain data, then we should not be sending it.

**Kind**: instance method of <code>[RequestBody](#RequestBody)</code>  
<a name="PropertyBase+forEachParent"></a>

### requestBody.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[RequestBody](#RequestBody)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### requestBody.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[RequestBody](#RequestBody)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### requestBody.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[RequestBody](#RequestBody)</code>  
<a name="PropertyBase+meta"></a>

### requestBody.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[RequestBody](#RequestBody)</code>  
<a name="PropertyBase+parent"></a>

### requestBody.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[RequestBody](#RequestBody)</code>  
<a name="RequestBody.MODES"></a>

### RequestBody.MODES : <code>enum</code>
MODES

**Kind**: static enum of <code>[RequestBody](#RequestBody)</code>  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| raw | <code>string</code> | <code>&quot;raw&quot;</code> | 
| formdata | <code>string</code> | <code>&quot;formdata&quot;</code> | 
| urlencoded | <code>string</code> | <code>&quot;urlencoded&quot;</code> | 
| file | <code>string</code> | <code>&quot;file&quot;</code> | 

<a name="Request"></a>

## Request ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Request](#Request) ⇐ <code>[Property](#Property)</code>
    * [new Request(options)](#new_Request_new)
    * _instance_
        * [.url](#Request+url) : <code>[Url](#Url)</code>
        * [.headers](#Request+headers) : <code>[HeaderList](#HeaderList)</code>
        * [.method](#Request+method) : <code>String</code>
        * [.body](#Request+body) : <code>[RequestBody](#RequestBody)</code> &#124; <code>undefined</code>
        * [.auth](#Request+auth) : <code>[RequestAuth](#RequestAuth)</code>
        * [.proxy](#Request+proxy) : <code>[ProxyConfig](#ProxyConfig)</code>
        * [.certificate](#Request+certificate) : <code>[Certificate](#Certificate)</code> &#124; <code>undefined</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.update(options)](#Request+update)
        * [.getHeaders([options])](#Request+getHeaders)
        * [.forEachHeader(callback)](#Request+forEachHeader)
        * [.addHeader(header)](#Request+addHeader)
        * [.removeHeader(toRemove, options)](#Request+removeHeader)
        * [.upsertHeader(header)](#Request+upsertHeader)
        * [.addQueryParams(params)](#Request+addQueryParams)
        * [.removeQueryParams(params)](#Request+removeQueryParams)
        * [.toJSON()](#Request+toJSON) ⇒ <code>Object</code>
        * [.clone()](#Request+clone) ⇒ <code>[Request](#Request)</code>
        * [.authorize()](#Request+authorize) ⇒ <code>[Request](#Request)</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.isRequest(obj)](#Request.isRequest) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#Request..definition)

<a name="new_Request_new"></a>

### new Request(options)
A Postman HTTP request object


| Param | Type |
| --- | --- |
| options | <code>Object</code> | 

<a name="Request+url"></a>

### request.url : <code>[Url](#Url)</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Request+headers"></a>

### request.headers : <code>[HeaderList](#HeaderList)</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Request+method"></a>

### request.method : <code>String</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Request+body"></a>

### request.body : <code>[RequestBody](#RequestBody)</code> &#124; <code>undefined</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Request+auth"></a>

### request.auth : <code>[RequestAuth](#RequestAuth)</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Request+proxy"></a>

### request.proxy : <code>[ProxyConfig](#ProxyConfig)</code>
**Kind**: instance property of <code>[Request](#Request)</code>  
<a name="Request+certificate"></a>

### request.certificate : <code>[Certificate](#Certificate)</code> &#124; <code>undefined</code>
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
<a name="Request+update"></a>

### request.update(options)
Updates the different properties of the request.

**Kind**: instance method of <code>[Request](#Request)</code>  

| Param | Type |
| --- | --- |
| options | <code>Object</code> | 

<a name="Request+getHeaders"></a>

### request.getHeaders([options])
Returns an object where the key is a header name and value is the header value.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Note**: If multiple headers are present in the same collection with same name, but different case
(E.g "x-forward-port" and "X-Forward-Port", and `options.ignoreCase` is set to true, the result will contain
the value of the header which occurs the last.  

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| options.ignoreCase | <code>Boolean</code> | When set to "true", will ensure that all the header keys are lower case. |
| options.enabled | <code>Boolean</code> | Only get the enabled headers |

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
| header | <code>[Header](#Header)</code> &#124; <code>Object</code> | Can be a {Header} object,                      or a raw header object. |

<a name="Request+removeHeader"></a>

### request.removeHeader(toRemove, options)
Removes a header from the request.

**Kind**: instance method of <code>[Request](#Request)</code>  

| Param | Type | Description |
| --- | --- | --- |
| toRemove | <code>String</code> &#124; <code>[Header](#Header)</code> | A header object to remove, or a string containing the header key. |
| options |  |  |
| options.ignoreCase | <code>Boolean</code> | If set to true, ignores case while removing the header. |

<a name="Request+upsertHeader"></a>

### request.upsertHeader(header)
Updates or inserts the given header.

**Kind**: instance method of <code>[Request](#Request)</code>  

| Param |
| --- |
| header | 

<a name="Request+addQueryParams"></a>

### request.addQueryParams(params)
Add query parameters to the request.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Todo:**: Rename this?  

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
<a name="Request+authorize"></a>

### request.authorize() ⇒ <code>[Request](#Request)</code>
Creates a copy of this request, with the appropriate auth headers or parameters added.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Note**: This function does not take care of resolving variables.  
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
<a name="PropertyBase+forEachParent"></a>

### request.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### request.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Request](#Request)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+meta"></a>

### request.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Request](#Request)</code>  
<a name="PropertyBase+parent"></a>

### request.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Request](#Request)</code>  
<a name="Request.isRequest"></a>

### Request.isRequest(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of [ItemGroup](#ItemGroup).

**Kind**: static method of <code>[Request](#Request)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Request..definition"></a>

### Request~definition
**Kind**: inner typedef of <code>[Request](#Request)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| url | <code>String</code> &#124; <code>[Url](#Url)</code> | The URL of the request. This can be a [Url~definition](Url~definition) or a string. |
| method | <code>String</code> | The request method, e.g: "GET" or "POST". |
| header | <code>[Array.&lt;definition&gt;](#Header..definition)</code> | The headers that should be sent as a part of this request. |
| body | <code>RequestBody~definition</code> | The request body definition. |
| auth | <code>[definition](#RequestAuth..definition)</code> | The authentication/signing information for this request. |
| proxy | <code>[definition](#ProxyConfig..definition)</code> | The proxy information for this request. |
| certificate | <code>[definition](#Certificate..definition)</code> | The certificate information for this request. |

<a name="Response"></a>

## Response ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Response](#Response) ⇐ <code>[Property](#Property)</code>
    * [new Response(options)](#new_Response_new)
    * _instance_
        * [.originalRequest](#Response+originalRequest) : <code>[Request](#Request)</code>
        * ~~[.status](#Response+status) : <code>String</code>~~
        * [.code](#Response+code) : <code>Number</code>
        * [.headers](#Response+headers) : <code>[HeaderList](#HeaderList)</code>
        * [.body](#Response+body) : <code>String</code>
        * [.cookies](#Response+cookies) : <code>[PropertyList.&lt;Cookie&gt;](#Cookie)</code>
        * [.responseTime](#Response+responseTime) : <code>Number</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.reason()](#Response+reason) ⇒ <code>String</code> &#124; <code>undefined</code>
        * [.text()](#Response+text) ⇒ <code>String</code> &#124; <code>undefined</code>
        * [.json([reviver], [strict])](#Response+json) ⇒ <code>Object</code>
        * [.dataURI()](#Response+dataURI) ⇒ <code>String</code>
        * [.size()](#Response+size) ⇒ <code>Number</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.isResponse(obj)](#Response.isResponse) ⇒ <code>Boolean</code>
        * [.createFromNode(response)](#Response.createFromNode) ⇒ <code>Object</code>
    * _inner_
        * [~definition](#Response..definition)

<a name="new_Response_new"></a>

### new Response(options)
Response holds data related to the request body. By default, it provides a nice wrapper for url-encoded,
form-data, and raw types of request bodies.


| Param | Type |
| --- | --- |
| options | <code>[definition](#Response..definition)</code> | 

<a name="Response+originalRequest"></a>

### response.originalRequest : <code>[Request](#Request)</code>
**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Response+status"></a>

### ~~response.status : <code>String</code>~~
***Deprecated***

**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Response+code"></a>

### response.code : <code>Number</code>
**Kind**: instance property of <code>[Response](#Response)</code>  
<a name="Response+headers"></a>

### response.headers : <code>[HeaderList](#HeaderList)</code>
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
<a name="Response+reason"></a>

### response.reason() ⇒ <code>String</code> &#124; <code>undefined</code>
Get the http response reason phrase based on the current response code.

**Kind**: instance method of <code>[Response](#Response)</code>  
<a name="Response+text"></a>

### response.text() ⇒ <code>String</code> &#124; <code>undefined</code>
Get the response body as a string/text.

**Kind**: instance method of <code>[Response](#Response)</code>  
<a name="Response+json"></a>

### response.json([reviver], [strict]) ⇒ <code>Object</code>
Get the response body as a JavaScript object. Note that it throws an error if the response is not a valid JSON

**Kind**: instance method of <code>[Response](#Response)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [reviver] | <code>function</code> |  |  |
| [strict] | <code>Boolean</code> | <code>false</code> | Specify whether JSON parsing will be strict. This will fail on comments and BOM |

**Example**  
```js
// assuming that the response is stored in a collection instance `myCollection`
var response = myCollection.items.one('some request').responses.idx(0),
    jsonBody;
try {
    jsonBody = response.json();
}
catch (e) {
    console.log("There was an error parsing JSON ", e);
}
// log the root-level keys in the response JSON.
console.log('All keys in json response: ' + Object.keys(json));
```
<a name="Response+dataURI"></a>

### response.dataURI() ⇒ <code>String</code>
Converts the response to a dataURI that can be used for storage or serialisation. The data URI is formed using
the following syntax `data:<content-type>;baseg4, <base64-encoded-body>`.

**Kind**: instance method of <code>[Response](#Response)</code>  
**Todo**

- [ ] write unit tests

<a name="Response+size"></a>

### response.size() ⇒ <code>Number</code>
Get the response size by computing the same from content length header or using the actual response body.

**Kind**: instance method of <code>[Response](#Response)</code>  
**Todo**

- [ ] write unit tests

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
<a name="PropertyBase+forEachParent"></a>

### response.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Response](#Response)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### response.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Response](#Response)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### response.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Response](#Response)</code>  
<a name="PropertyBase+meta"></a>

### response.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Response](#Response)</code>  
<a name="PropertyBase+parent"></a>

### response.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Response](#Response)</code>  
<a name="Response.isResponse"></a>

### Response.isResponse(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of [ItemGroup](#ItemGroup).

**Kind**: static method of <code>[Response](#Response)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Response.createFromNode"></a>

### Response.createFromNode(response) ⇒ <code>Object</code>
Converts the response object from the request module to the postman responseBody format

**Kind**: static method of <code>[Response](#Response)</code>  
**Returns**: <code>Object</code> - The transformed responseBody  
**Todo**

- [ ] Add a key: `originalRequest` to the returned object as well, referring to response.request


| Param | Type | Description |
| --- | --- | --- |
| response | <code>Object</code> | The response object, as received from the request module |

<a name="Response..definition"></a>

### Response~definition
**Kind**: inner typedef of <code>[Response](#Response)</code>  
**Todo**

- [ ] pluralise `header`, `cookie`

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| code | <code>Number</code> | define the response code |
| reason | <code>String</code> | optionally, if the response has a non-standard response code reason, provide it here |
| header | <code>[Array.&lt;definition&gt;](#Header..definition)</code> |  |
| cookie | <code>[Array.&lt;definition&gt;](#Cookie..definition)</code> |  |
| body | <code>String</code> |  |
| stream | <code>Buffer</code> &#124; <code>ByteArray</code> |  |
| responseTime | <code>Number</code> |  |

<a name="Script"></a>

## Script ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Script](#Script) ⇐ <code>[Property](#Property)</code>
    * [new Script(options)](#new_Script_new)
    * _instance_
        * [.type](#Script+type) : <code>string</code>
        * [.src](#Script+src) : <code>[Url](#Url)</code>
        * [.exec](#Script+exec) : <code>Array.&lt;string&gt;</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.toSource()](#Script+toSource) ⇒ <code>String</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.isScript(obj)](#Script.isScript) ⇒ <code>Boolean</code>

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
<a name="PropertyBase+forEachParent"></a>

### script.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Script](#Script)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### script.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Script](#Script)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### script.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Script](#Script)</code>  
<a name="PropertyBase+meta"></a>

### script.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Script](#Script)</code>  
<a name="PropertyBase+parent"></a>

### script.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Script](#Script)</code>  
<a name="Script.isScript"></a>

### Script.isScript(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of [ItemGroup](#ItemGroup).

**Kind**: static method of <code>[Script](#Script)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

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
        * ~~[.getRaw()](#Url+getRaw) ⇒ <code>string</code>~~
        * [.toString([forceProtocol])](#Url+toString) ⇒ <code>string</code>
        * [.getPath([options])](#Url+getPath) ⇒ <code>string</code>
        * [.getQueryString([options])](#Url+getQueryString) ⇒ <code>String</code>
        * [.getPathWithQuery()](#Url+getPathWithQuery) ⇒ <code>\*</code> &#124; <code>string</code>
        * [.getHost()](#Url+getHost) ⇒ <code>string</code>
        * [.getRemote(options)](#Url+getRemote) ⇒ <code>\*</code>
        * [.getOAuth1BaseUrl()](#Url+getOAuth1BaseUrl)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.parse(url)](#Url.parse) ⇒ <code>Object</code>
        * [.isUrl(obj)](#Url.isUrl) ⇒ <code>Boolean</code>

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

<a name="Url+getRaw"></a>

### ~~url.getRaw() ⇒ <code>string</code>~~
***Deprecated***

Unparses a {PostmanUrl} into a string.

**Kind**: instance method of <code>[Url](#Url)</code>  
<a name="Url+toString"></a>

### url.toString([forceProtocol]) ⇒ <code>string</code>
Unparses a {PostmanUrl} into a string.

**Kind**: instance method of <code>[Url](#Url)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [forceProtocol] | <code>Boolean</code> | Forces the URL to have a protocol |

<a name="Url+getPath"></a>

### url.getPath([options]) ⇒ <code>string</code>
Returns the request path, with a leading '/'.

**Kind**: instance method of <code>[Url](#Url)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| options.unresolved | <code>Object</code> | If set to true, path variables will not be processed |

<a name="Url+getQueryString"></a>

### url.getQueryString([options]) ⇒ <code>String</code>
Returns the stringified query string for this URL.

**Kind**: instance method of <code>[Url](#Url)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| options.encode | <code>Boolean</code> | Enables URL encoding when processing the query string. |

<a name="Url+getPathWithQuery"></a>

### url.getPathWithQuery() ⇒ <code>\*</code> &#124; <code>string</code>
Returns the complete path, including the query string.

**Kind**: instance method of <code>[Url](#Url)</code>  
**Example**  
```js
/something/postman?hi=notbye
```
<a name="Url+getHost"></a>

### url.getHost() ⇒ <code>string</code>
Returns the host only

**Kind**: instance method of <code>[Url](#Url)</code>  
<a name="Url+getRemote"></a>

### url.getRemote(options) ⇒ <code>\*</code>
Returns the host *and* port (if any), separated by a ":"

**Kind**: instance method of <code>[Url](#Url)</code>  

| Param | Type |
| --- | --- |
| options | <code>Object</code> | 
| options.forcePort | <code>Boolean</code> | 

<a name="Url+getOAuth1BaseUrl"></a>

### url.getOAuth1BaseUrl()
Returns a OAuth1.0-a compatible representation of the request URL, also called "Base URL".
For details, http://oauth.net/core/1.0a/#anchor13

todo: should we ignore the auth parameters of the URL or not? (the standard does not mention them)
we currently are.

**Kind**: instance method of <code>[Url](#Url)</code>  
<a name="PropertyBase+forEachParent"></a>

### url.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Url](#Url)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### url.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Url](#Url)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### url.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Url](#Url)</code>  
<a name="PropertyBase+meta"></a>

### url.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Url](#Url)</code>  
<a name="PropertyBase+parent"></a>

### url.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Url](#Url)</code>  
<a name="Url.parse"></a>

### Url.parse(url) ⇒ <code>Object</code>
Parses a string to a PostmanUrl, decomposing the URL into it's constitutent parts, such as
path, host, port, etc.

**Kind**: static method of <code>[Url](#Url)</code>  

| Param | Type |
| --- | --- |
| url | <code>String</code> | 

<a name="Url.isUrl"></a>

### Url.isUrl(obj) ⇒ <code>Boolean</code>
Checks whether an object is a Url

**Kind**: static method of <code>[Url](#Url)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="VariableList"></a>

## VariableList ⇐ <code>[PropertyList](#PropertyList)</code>
**Kind**: global class  
**Extends:** <code>[PropertyList](#PropertyList)</code>  

* [VariableList](#VariableList) ⇐ <code>[PropertyList](#PropertyList)</code>
    * [new VariableList(populate, environment, global)](#new_VariableList_new)
    * _instance_
        * [.replace(str, [overrides])](#VariableList+replace) ⇒ <code>String</code>
        * [.substitute(obj, [overrides], [mutate])](#VariableList+substitute) ⇒ <code>Array</code> &#124; <code>Object</code>
        * [.syncFromObject(obj, [track])](#VariableList+syncFromObject) ⇒ <code>Object</code>
        * [.syncToObject([obj])](#VariableList+syncToObject) ⇒ <code>Object</code>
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
        * [.isVariableList(obj)](#VariableList.isVariableList) ⇒ <code>Boolean</code>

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

<a name="VariableList+syncFromObject"></a>

### variableList.syncFromObject(obj, [track]) ⇒ <code>Object</code>
Using this function, one can sync the values of this variable list from a reference object.

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| obj | <code>Object</code> | 
| [track] | <code>Boolean</code> | 

<a name="VariableList+syncToObject"></a>

### variableList.syncToObject([obj]) ⇒ <code>Object</code>
Transfar all variables from this list to an object

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| [obj] | <code>Object</code> | 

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

<a name="PropertyList+clear"></a>

### variableList.clear()
Removes all items in the list

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  
<a name="PropertyList+populate"></a>

### variableList.populate(items)
Load one or more items

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+repopulate"></a>

### variableList.repopulate(items)
Clears the list and adds new items.

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+all"></a>

### variableList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  
<a name="PropertyList+one"></a>

### variableList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference. If multiple values are allowed, the last value is returned.

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+get"></a>

### variableList.get(key) ⇒ <code>PropertyList.Type</code>
Get the value of an item in this list. This is similar to [PropertyList.one](PropertyList.one) barring the fact that it
returns the value of the underlying type of the list content instead of the item itself.

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| key | <code>String</code> &#124; <code>function</code> | 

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

<a name="PropertyList+toObject"></a>

### variableList.toObject() ⇒ <code>Object</code>
Converts a list of Properties into an object where key is `_postman_propertyIndexKey` and value is determined
by the `valueOf` function

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  
<a name="PropertyList+toString"></a>

### variableList.toString() ⇒ <code>String</code>
Adds ability to convert a list to a string provided it's underlying format has unparse function defined

**Kind**: instance method of <code>[VariableList](#VariableList)</code>  
<a name="VariableList.isVariableList"></a>

### VariableList.isVariableList(obj) ⇒ <code>Boolean</code>
Checks whether an object is a VariableList

**Kind**: static method of <code>[VariableList](#VariableList)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="VariableScope"></a>

## VariableScope ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [VariableScope](#VariableScope) ⇐ <code>[Property](#Property)</code>
    * [new VariableScope(definition)](#new_VariableScope_new)
    * _instance_
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.variables()](#VariableScope+variables) ⇒ <code>Object</code>
        * [.has(variableName)](#VariableScope+has) ⇒ <code>Boolean</code>
        * [.get(key)](#VariableScope+get) ⇒ <code>\*</code>
        * [.set(key, value, [type])](#VariableScope+set)
        * [.unset()](#VariableScope+unset)
        * [.clear()](#VariableScope+clear)
        * [.toJSON()](#VariableScope+toJSON) ⇒ <code>Object</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.isVariableScope(obj)](#VariableScope.isVariableScope) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#VariableScope..definition)

<a name="new_VariableScope_new"></a>

### new VariableScope(definition)
VariableScope is a representation of a list of variables in Postman, such as the environment variables or the
globals. Using this object, it is easy to perform operations on this list of variables such as get a variable or
set a variable.


| Param | Type | Description |
| --- | --- | --- |
| definition | <code>[definition](#VariableScope..definition)</code> | The constructor accepts an initial set of values for initialising the scope |

**Example** *(Load a environment from file, modify and save back)*  
```js
var fs = require('fs'), // assuming NodeJS
    env,
    sum;

// load env from file assuming it has initial data
env = new VariableScope(JSON.parse(fs.readFileSync('./my-postman-environment.postman_environment').toString()));

// get two variables and add them
sum = env.get('one-var') + env.get('another-var');

// save it back in environment and write to file
env.set('sum', sum, 'number');
fs.writeFIleSync('./sum-of-vars.postman_environment', JSON.stringify(env.toJSON()));
```
<a name="Property+id"></a>

### variableScope.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[VariableScope](#VariableScope)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### variableScope.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[VariableScope](#VariableScope)</code>  
<a name="Property+disabled"></a>

### variableScope.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[VariableScope](#VariableScope)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### variableScope.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[VariableScope](#VariableScope)</code>  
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
<a name="VariableScope+variables"></a>

### variableScope.variables() ⇒ <code>Object</code>
Get a copy of all variables in form of a plain object. This is useful for iteration and other use.

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  
**Example** *(Iterate on all variables)*  
```js
var env = new VariableScope([{
        key: 'var1',
        value: 'one'
    }, {
        key: 'var2',
        value: 2,
        type: 'number'
    }, {
        key: 'var3',
        value: true,
        type: 'boolean'
    }]),
    obj;

// get all variables consolidated as an object
obj = env.variables();

Object.keys(obj).forEach(function(varname) {
    console.log(obj[varname]); // log all variables
});
```
<a name="VariableScope+has"></a>

### variableScope.has(variableName) ⇒ <code>Boolean</code>
Determines whether one particular variable is defined in this scope of variables.

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  

| Param | Type |
| --- | --- |
| variableName | <code>String</code> | 

<a name="VariableScope+get"></a>

### variableScope.get(key) ⇒ <code>\*</code>
Fetches a variable from the current scope.

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  
**Returns**: <code>\*</code> - The value of the specified variable in the current context.  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The name of the variable to set. |

<a name="VariableScope+set"></a>

### variableScope.set(key, value, [type])
Creates a new variable, or updates an existing one.

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The name of the variable to set. |
| value | <code>\*</code> | The value of the variable to be set. |
| [type] | <code>[types](#Variable.types)</code> | Optionally, the value of the variable can be set to a type |

<a name="VariableScope+unset"></a>

### variableScope.unset()
Removes the variable with the specified name.

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  
<a name="VariableScope+clear"></a>

### variableScope.clear()
Removes *all* variables from the current scope. This is a destructive action.

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  
<a name="VariableScope+toJSON"></a>

### variableScope.toJSON() ⇒ <code>Object</code>
Convert this variable scope into a JSON serialisable object. Useful to transport or store, environment and
globals as a whole.

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  
**Overrides:** <code>[toJSON](#PropertyBase+toJSON)</code>  
<a name="Property+describe"></a>

### variableScope.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  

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

### variableScope.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### variableScope.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+meta"></a>

### variableScope.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  
<a name="PropertyBase+parent"></a>

### variableScope.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[VariableScope](#VariableScope)</code>  
<a name="VariableScope.isVariableScope"></a>

### VariableScope.isVariableScope(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of [VariableScope](#VariableScope).

**Kind**: static method of <code>[VariableScope](#VariableScope)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="VariableScope..definition"></a>

### VariableScope~definition
Environment and Globals of postman is exported and imported in a specified data structure. This data structure can be
passed on to the constructor parameter of [VariableScope](#VariableScope) or [VariableList](#VariableList) to instantiate an instance of
the same with pre-populated values from arguments.

**Kind**: inner typedef of <code>[VariableScope](#VariableScope)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| id | <code>String</code> | ID of the scope |
| name | <code>String</code> | A name of the scope |
| values | <code>[Array.&lt;definition&gt;](#Variable..definition)</code> | A list of variables defined in an array in form of `{name:String, value:String}` |

**Example** *(JSON definition of a VariableScope (environment, globals, etc))*  
```js
{
  "name": "globals",
  "values": [{
    "key": "var-1",
    "value": "value-1"
  }, {
    "key": "var-2",
    "value": "value-2"
  }]
}
```
<a name="Variable"></a>

## Variable ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Variable](#Variable) ⇐ <code>[Property](#Property)</code>
    * [new Variable([definition])](#new_Variable_new)
    * _instance_
        * [.type](#Variable+type) : <code>[types](#Variable.types)</code>
        * [.value](#Variable+value) : <code>\*</code>
        * [.key](#Variable+key) : <code>String</code>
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
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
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
<a name="Variable+key"></a>

### variable.key : <code>String</code>
The name of the variable. This is used for referencing this variable from other locations and scripts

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
<a name="PropertyBase+forEachParent"></a>

### variable.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Variable](#Variable)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### variable.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Variable](#Variable)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### variable.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Variable](#Variable)</code>  
<a name="PropertyBase+meta"></a>

### variable.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Variable](#Variable)</code>  
<a name="PropertyBase+parent"></a>

### variable.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Variable](#Variable)</code>  
<a name="Variable.types"></a>

### Variable.types : <code>enum</code>
The possible supported types of a variable is defined here. The keys defined here are the possible values of
[type](#Variable+type).

Additional variable types can be supported by adding the type-casting function to this enumeration.

**Kind**: static enum of <code>[Variable](#Variable)</code>  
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
    * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
    * [.findInParents(property)](#PropertyBase+findInParents)
    * [.toJSON()](#PropertyBase+toJSON)
    * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
    * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>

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

<a name="PropertyBase+forEachParent"></a>

### version.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Version](#Version)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### version.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Version](#Version)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### version.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Version](#Version)</code>  
<a name="PropertyBase+meta"></a>

### version.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Version](#Version)</code>  
<a name="PropertyBase+parent"></a>

### version.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Version](#Version)</code>  
