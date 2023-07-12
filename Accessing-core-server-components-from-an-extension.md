Typically you will need to access other parts of the server from an extension
in order to do something useful. You should explore the API offered by the
`app` object passed to the `run()` method of the extension to see what is
available to you; the most frequently used properties and methods of the
`app` object are as follows:

- `app.client_registry` allows you to access the clients connected to the
  server. This property is a _registry_ (derived from the
  `flockwave.server.registries.base.RegistryBase`) class that allows lookups
  by IDs with its `find_by_id()` method and listing all registered IDs with
  the `ids` property. You can also iterate over it as if it was a regular
  Python iterable.

- `app.extension_manager` provides a handle to the extension manager of the
  server. Typically you use this property to talk to other extensions using
  their public API. Calling `app.extension_manager.import_api()` with the
  name of another extension returns a Python dictionary mapping public method
  names of that extension to the corresponding functions.

- `app.object_registry` allows you to access all the model objects registered
  in the server; typically you would use this registry to access the UAVs
  known to the server (but there may also be other types of model objects).
  This registry also allows you to list certain types of objects in the
  registry with the `ids_by_type()` method. For instance, to query the IDs of
  all UAVs, call `app.object_registry.ids_by_type()` with the
  `flockwave.server.model.UAV` class as its argument.

- `app.uav_driver_registry` allows you to access all the classes that are
  registered in the server as UAV _drivers_, i.e. objects that know how to talk
  to a certain type of UAV. Each UAV in the system has a `driver` property that
  points to an instance of one of these driver classes.

- `app.find_uav_by_id()` allows you to find a UAV in the object registry of the
  application by its ID. It receives a string ID and returns an object derived
  from the `flockwave.server.model.UAV` class, or `None` if the UAV with the
  given ID is not registered in the app.
