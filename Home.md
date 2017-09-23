# ConfEagerJS Documentation

[![ConfEagerJS Build Status at Travis CI](https://api.travis-ci.org/avivcarmis/conf-eager-js.svg?branch=master)]("https://api.travis-ci.org/avivcarmis/conf-eager-js.svg?branch=master")

ConfEagerJS is an eager, strongly-typed configuration library for JavaScript, designed to maximize runtime safety, while maintaining lightweight, easy integration and dynamic nature.

> Note that this page contains code snippets mostly written in TypeScript. The reason for that is the fact that it better demonstrates the power of ConfEagerJS due to strong typing, and provide a simpler interface to declare class properties. Most of the code snippets contain pure JavaScript and should be easily understood by a JavaScript developer. For those who are familiar with Object Oriented Programming but not familiar with TypeScript, you'll mainly see class properties with a `readonly` modifier, this means that this property is `public` and unmodifiable. Reading a bit about TypeScript is warmly encouraged.

## Getting Started

### The Main Entities
ConfEagerJS library provides 3 main entities:
- Configuration Class (`ConfEager`) which declare the properties we want to read into memory.
- Configuration Property (`ConfEagerProperty`) which declares the actual name and type of each property.
- Configuration Source (`ConfEagerSource`) which connects to a data source and populates the data into the configuration class properties.

To show this in action, let's start with super simple example in which we would like to read and validate 2 configuration properties from the environment variables.

First, let's define the properties we would like to read by declaring our Configuration Class, which contains the two Configuration Properties:

```typescript
class LocalConfiguration extends ConfEager {
    readonly enableLogs = new ConfEagerProperties.Boolean();
    readonly logDirectory = new ConfEagerProperties.String();
}
```

This declares the properties we would like to read, their type and their property names. Everything here is fully customizable, and we've used `boolean` and `string` out-of-the-box properties (more on that later).
Now in order to load them from the environment variables, we use the out-of-the-box EnvironmentVariables configuration source:

```typescript
const source = new ConfEagerSources.EnvironmentVariables();
const localConfiguration = new LocalConfiguration();
source.bind(localConfiguration);
```

This will look for properties named `enableLogs` and `logDirectory` in the environment variables, if one of them is not found, it will throw a `MissingPropertiesError`. Then it maps the extracted values into types `boolean` and `string`, if one of them fails to parse due to illegal value, it will throw a `IllegalPropertyValueError`. Then it binds the `localConfiguration` instance to the source; This means that if the source changes, the in-memory values of `localConfiguration` properties gets immediately updated. This is not useful in this case of environment variables, but may very well be useful when using files as sources, or any other source that may get live updates.

Then in order to read the configuration:

```typescript
const enableLogs = localConfiguration.enableLogs.get(); // returns a string
const logDirectory = localConfiguration.logDirectory.get(); // returns a boolean 
```

Few notes before moving on:
- Note the hierarchy of the main 3 entities:
    - We declare a Configuration Class (which inherits `ConfEager`)
        - A configuration class contains Configuration Property properties (which inherit `ConfProperty`)
    - Then we use a Configuration Source (which inherits `ConfEagerSource`) to bind and populate the configuration class instance.
- Property names may be overridden (e.g. field `enableLogs` may be read from property named `enable_logs`), [More on that in ConfEagerProperty section](#property-keys "More on that in ConfEagerProperty section").
- Properties are required by default, but may be optional. [More on that in ConfEagerProperty section](#required-vs-optional-properties "More on that in ConfEagerProperty section").
- Many other out-of-the-box property types are available, but also may easily be created. [More on that in ConfEagerProperty section](#out-of-the-box-property-types "More on that in ConfEagerProperty section").
- [A few out-of-the-box configuration sources](#out-of-the-box-configuration-sources "A few out-of-the-box configuration sources") (other than environment variables) are available, but also may easily be created. [More on that in ConfEagerSource section](#configuration-source "More on that in ConfEagerSource section").

### Customization
As mentioned above, by default, ConfEagerJS provides `ConfEagerSource` implementations which read environment variables. In order to read configuration from MySQL, for example, we may use an implementation like this one:
```typescript
const mysql = require('mysql');

class ConfEagerMySQLSource extends ConfEagerSource {

    private readonly _data: {[key: string]: string};

    constructor(private readonly refreshInterval: number,
                private readonly host: string,
                private readonly user: string,
                private readonly password: string,
                private readonly database: string) {
        super();
        this._data = {};
    }

    load() {
        setInterval(() => this.load, this.refreshInterval);
        const __this = this;
        return new Promise<void>((resolve, reject) => {
            const connection = mysql.createConnection({
                host: __this.host,
                user: __this.user,
                password: __this.password,
                database: __this.database
            });
            connection.connect();
            connection.query('SELECT * FROM config', (error: any, results: {[key: string]: string}[]) => {
                if (error) {
                    reject(error);
                }
                else {
                    for (const result of results) {
                        __this._data[result["key"]] = result["value"];
                    }
                    __this.notifyUpdate();
                    resolve();
                }
            });
        });
    }

    protected get(path: string[]): string | null | undefined {
        return this._data[path[0]];
    }

}
```

Then in order to use it we can do:

```typescript
const source = new ConfEagerMySQLSource(30000, "localhost", "username", "password", "db");
const localConfiguration = new LocalConfiguration();
source.load().then(() => source.bind(localConfiguration)});
```

Few notes before moving on:
- The same way, we may use any other source, such as local files, Consul KV, ZooKeeper, Redis or any other local or remote source we like.
- This is just an example implementation, it may be implemented using any other specific client and in any other way, as long as we fully initialize the data before calling `bind` method.
- Note that the database information is needed to connect; This may be taken from some local configuration source, e.g. environment variables, local configuration file, etc. We just need to define another configuration class with some local configuration source, initialize it, and then use the resulted configuration to connect to the remote configuration source here. This actually is considered a good practice, in which we separate our local configuration (i.e. paths on current machine, machine identity, etc...) from cluster configuration (i.e. business logic parameters, or other configuration that relates to other nodes in the cluster).
- Note that this implementation support updates using interval. A better implementation would involve some kind of mechanism to subscribe for updates. When we want to trigger an update for all bound configuration instances we may call the inherited `notifyUpdate()` method. [More on that in ConfEagerSource section](#updating-data "More on that in ConfEagerSource section").

## In More Detail

### Configuration Class
A ConfEager configuration class is denoted by the class `ConfEager`. The purpose of this class is to declare the properties we want to read.

This is done by extending `ConfEager`, and adding property class fields. Preferably, property fields should be declared `public readonly` so that no getter methods will be needed and no outside modification may be possible.

###### Environment
Additionally, a prefix path may be set to all of the property keys by
overriding `pathKeys` method. This may be used to tell confeager to lookup
property names in a specified path in the source. If for example the source
is a YAML file that looks like that:

```yaml
dataCenter1:
 staging:
   url: http://staging.dc1.example.com
 production:
   url: http://production.dc1.example.com
dataCenter2:
 staging:
   url: http://staging.dc2.example.com
 production:
   url: http://production.dc2.example.com
```

and we would like to host the value of dataCenter1's staging, we may use
pathKeys to return `["dataCenter1", "staging"]` and have a single property
called `url`, then we would get the value of `dataCenter1.staging.url`

### Configuration Property
A ConfEager configuration property is denoted by the class `ConfEagerProperty` The purpose of this class is to declare the actual name and type of each property.

###### Required vs. Optional Properties
By default, a configuration property is required, and if missing from the source, a `MissingPropertiesError` will be thrown. To denote a property as optional, we may call the `withDefaultValue` method:

```typescript
class Configuration extends ConfEager {
    readonly enableLogs = new ConfEagerProperties.Boolean().withDefaultValue(true);
}
```
At this point, if `enableLogs` property is missing from the source, it will receive the value of `true`.

###### Property Keys
By default, a configuration property value is looked up in the source by the name of the property field. For example, if we declare:
```typescript
class Configuration extends ConfEager {
    readonly enableLogs = new ConfEagerProperties.Boolean();
}
```
then the source data is scanned to contain a property named `enableLogs`. To override it, we need to pass a different property name to the property constructor using the `withPropertyName` method:

```typescript
class Configuration extends ConfEager {
    readonly enableLogs = new ConfEagerProperties.Boolean().withPropertyName("ENABLE_LOGS");
}
```
At this point, the source will be scanned for a property named `ENABLE_LOGS`, and it's values will be populated and bound to the `enableLogs` property field.

###### Property Types
Property values are extracted from the source as strings. The responsibility of parsing this string to the actual property value lies upon the `ConfEagerPropery`. For instance, if we have a `boolean` property, then valid values of the extracted string may be `"true"`, `"false"`, `"0"` or `"1"`. Any other case should not be accepted. This is done through the `ConfEagerPropery` `map(value: string): T` method.
This means that we can actually create a property class for any type we want. For example, we can easily implement a `Date` property:

```typescript
class DateProperty extends ConfEagerProperty<Date> {

    protected map(value: string): Date {
        const result = new Date(value);
        if (isNaN(result.getTime())) {
            throw new IllegalPropertyValueError("date", value);
        }
        return result;
    }

}
```
Now when we do:
```typescript
class Configuration extends ConfEager {
    readonly date = new DateProperty();
}
```
and when we bind this configuration to a source, we actually validate the `date` property to exist and contain a valid date value. Then we can the resulted `Date` object using `configuration.date.get();`.

This way we may implement any property type we want, and parse them in any way we want. 

> Note that we must validate the object and not return null or any other invalid values.

###### Out-of-the-Box Property Types
ConfEagerJS provides out-of-the-box property types for `boolean`, `number`, `string`, `boolean[]`, `number[]`, `string[]`, any TypeScript `enum` and `enum[]`.
All of those are available under `ConfEagerProperties` namespace.

To use enums we can do:
```typescript
enum Example {
    VALUE1, VALUE2
}
class Configuration extends ConfEager {
    readonly example = new ConfEagerProperties.Enum(Example);
}
```

> Note that `Enum` constructor supports a second, optional, boolean parameter `caseSensitive`, which determines whether or not to enforce case sensitivity on the extracted value, which defaults to `false`. So in order to restrict case sensitivity, pass `true` as the second constructor parameter.

### Configuration Source
A ConfEager configuration source is denoted by the class `ConfEagerSource`. The purpose of this class is to connect to a data source and to populate the data into the configuration class properties.

To implement a custom configuration source, one must implement a single method `get(path: string[]): string | null | undefined`:

```typescript
class ConfEagerCustomSource extends ConfEagerSource {

    protected get(path: string[]): string | null | undefined {
        return "value";
    }

}
```

This is a dummy source which return the value `"value"` for every property name. This way, it's very simple to connect to any local or remove data source and retrieve all it's values. Then, when `get` method is called, return the matching value, or `null` if no value is found.
A MySQL source implementation example [can be found above](#customization "can be found above").

> Note that the `get(path: string[]): string | null | undefined` method receive an array of strings as the requested path, this exists to support data sources that may contain nested properties (for example, `yaml` or `json` files), in such a case we may want to use a utility function `ConfEagerSources.extractPath(data: any, path: string[]): string | null` to walk the requested path and extract the value, or null if the path cannot be found. In a case when we implement a source that does not support nested properties, like the above example, we can simply assume that the path array contains exactly one value, otherwise the `get` execution should fail to return a valid value and ConfEagerJS should detect it and show a proper error message.

###### Updating Data
Configuration sources support live updating of data, and this is up for the implementer to manage.
Upon the updating of data, the inherited `notifyUpdate()` method must be called in order to propagate the updates to all bound configuration instances.

For example, if we want to use a pub/sub client which provides a `registerForUpdates()` method, we can do:

```typescript
class ConfEagerCustomSource extends ConfEagerSource {

    private readonly _data: {[key: string]: string};

    private readonly _client: Client;

    constructor() {
        this._client = ...
        this._data = client.getData();
        const __this = this;
        this._client.registerForUpdates(() => {
            __this._data = __this._client.getData();
            __this..notifyUpdate();
        });
    }

    protected get(path: string[]): string | null | undefined {
        return this._data[path[0]];
    }

}
```

Note how we must first update the data, and then call the `notifyUpdate()` method.

Similarly, we can implement a scheduled task to be executed at a constant interval, extract all data and the notify update.

###### Binding
Once we've initialized all the data in the source, we may use the source to populate and bind any configuration class. This is done by calling `bind(confEagerObject: ConfEager)` method. For example:

```typescript
class LocalConfiguration extends ConfEager {
    readonly enableLogs = new ConfEagerProperties.Boolean();
}
```
and then:
```typescript
const localConfiguration = new LocalConfiguration();
source.bind(localConfiguration);
```

###### Out-of-the-Box Configuration Sources
ConfEagerJS provides the following out-of-the-box configuration sources:
- `ConfEagerSources.JsonFile` which read data from `json` files and supports file watch to track file updates.
- `ConfEagerSources.YamlFile` which read data from `yaml` files and supports file watch to track file updates.
- `ConfEagerSources.PropertiesFile` which read data from `properties` files and supports file watch to track file updates.
- `ConfEagerSources.EnvironmentVariables` which read data from the Environment Variables.
- `ConfEagerSources.Combinator` which receive other sources, and chain them one after the other for each property, until it is found in either of them.
- `ConfEagerSources.StubSource` which receive an object containing data and use it as it's source.