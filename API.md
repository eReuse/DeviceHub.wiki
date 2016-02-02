DeviceHub uses Python-Eve, which exposes a full API. The system is RESTFUL using HATEOAS, partially extends [Schema.org](http://schema.org), and uses a very limited (for now) subset of JSON-LD.
We use '@type' to set a type of object and '_id' to identify it.

Some DeviceHub can have turned on documentation for the API. As an example, we recommend taking a look at the API of [devicetag.io](https://api.devicetag.io/docs).

Built under Python-Eve, you can always [filter](http://python-eve.org/features.html#filtering),
[order](http://python-eve.org/features.html#sorting), and [embed](http://python-eve.org/features.html#embedded-resource-serialization) the results of any GET.

## General considerations about the API
First, read about [the general info](https://github.com/eReuse/DeviceHub#general-info) and the [events](https://github.com/eReuse/DeviceHub#events).

You can [filter](http://python-eve.org/features.html#filtering),
[order](http://python-eve.org/features.html#sorting), and [embed](http://python-eve.org/features.html#embedded-resource-serialization) in any GET, and **we advice** using it.

The API is in an early-stage. You can see many available resources, however not all of them are tested. You just should use the following ones, and everything is going to be ok:

| Action | Description |
| --- | --- |
| GET /devices | Retreive devices. See [working with devices](https://github.com/eReuse/DeviceHub/wiki/API#working-with-devices) |
| GET /devices/{_id} | Retreive a device. |
| GET /events | Retreive events. |
| GET /events/{_id} | Retreive an event. |
| GET /accounts | Look for accounts. |
| GET, PATCH /account/{_id or email} | Work with your account. |
| GET /places | Retreive places. |
| GET, POST, PATCH /places/{_id} | Work with a place. Set the 'devices' array in a place with PATCH to update the devices that are in a place. |
| POST /snapshot | Default method to create and update devices using the files generated from DeviceInventory. See [working with devices](https://github.com/eReuse/DeviceHub/wiki/API#working-with-devices) |

We will add more things to this list :smiley:

## Login
Prior to use the API, you need first to perform login.

### Petition
POST /login

| Parameter | Type |
| --- | --- |
| email| string |
|password|string|
### Answer
| Parameter | Type |
| --- | --- |
| token | string |
| password |string |
|role | string|
|email|string|
|_id|string (mongo's ObjectId)|
|databases| list(string) |
|defaultDatabase| string |

## Authentication
All petitions, except the one for login, need a header to authenticate:

| HTTP Header | Structure |
| --- | --- |
| Authentication | The word *Basic*, plus a spce, plus the token. You get the token when performing login. |

## Working with different databases
If, after doing login, you have received the fields *databases* and *defaultDatabase*, it means
the DeviceHub you are using is split into different databases. If you do POST /snapshot it won't work, because you need to tell DeviceHub which database you are using. To do so, you need to prepend the name of the database in the URL of the petition.

As an example, let's suppose you have received a list of ['db1', 'db2', 'db3'] in *databases*. Then:

| Example | Action to do |
| --- | --- |
| Get devices from db1 | GET /db1/devices |
| POST allocate in db2 (device must be in db2 too) | POST /db2/allocate |
| POST devices in db3 | POST /db3/snapshot |

And so on.

## Working with devices
Remember, we do not work directly with devices (except with GET), always use an event. So, do not try to POST to any device endpoint (component, computer, graphic card...), neither to Register.

To create a device, the only allowed way is perform POST /[snapshot](https://github.com/eReuse/DeviceHub#snapshot). You [can see](https://api.devicetag.io/docs)
that snapshot has a field called *Device* to introduce a full device and another field called
*Components* to introduce the components the device has.

We will unlock Register to manually create devices in the near future.

You can retrieve any device by doing GET /devices.