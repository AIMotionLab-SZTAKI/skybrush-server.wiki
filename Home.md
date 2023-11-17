# AIMotionlab Skybrush Extension
Welcome to the Wiki page for SZTAKI's experimental fork of the Skybrush server. For installation and basic setup, see the [readme file](https://github.com/AIMotionLab-SZTAKI/skybrush-server/blob/main/README.md). This Wiki page contains information regarding the inner workings of the server [where it differs from the stock Skybrush server](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/Changes-from-stock-Skybrush), and in particular the AIMotionlab extension. 
Before reading this wiki, you might want to also read [trio's documentation](https://trio.readthedocs.io/en/stable/index.html), as the Skybrush server relies heavily on this package, to handle asynchronous programming. This wiki supposes you're already familiar with trio. 

# Extension metadata and dependencies
Extension metadata (such as its description, configuration schema and so on)
and the list of other extensions that the extension depends on must be listed
in the `__init__.py` file of the extension in top-level variables named
`description`, `schema`, `dependencies` and so on. Refer to the sample
`__init__.py` file provided in the aimotionlab extension for more information.

# Anatomy of an extension
A Skybrush extension is usually a class derived from the `Extension` base
class, with an asynchronous `run()` method that gets invoked by the server
when the extension is loaded. The function receives three parameters:

- `app`, which is the global Skybrush Server app object of type
  `flockwave.server.app.SkybrushServer`.

- `configuration`, which is a dictionary holding the keys and values specified
  in the configuration of the extension in `sktybrushd.jsonc`

- `logger`, which is a standard Python logger object (from the `logging` module)
  that you can use from your extension to print into the server logs.

The base class also provides additional _synchronous_ hook functions that you
may use, but all of these are optional:

- `configure()` is invoked _before_ the extension is loaded and receives the
  configuration object only. You may use this to pre-process the configuration
  object and set instance variables based on it so you don't need to pollute
  `run()` with configuration-related things.

- `teardown()` is invoked when the extension is unloaded by the user, after the
   task corresponding to `run()` was already cancelled.

- `spinup()` is invoked when the first client connects to the server; you can
  use this to implement extensions that perform certain functions only when
  there are connected clients.

- `spindown()` is invoked when the last client disconnects from the server.

The `run()` method of the extension is a single asynchronous task that runs in
the top-level task group of the server, in a protected `try..catch` block to
ensure that exceptions raised from the extension do not crash the entire server.
However, typically you will want to run multiple asynchronous tasks from an
extension. You can enter the `use_nursery()` context manager from the main
task of the extension to open a Trio _nursery_ (i.e. an asynchronous task group),
and then you can call the `run_in_background()` method of the extension class
to spawn additional tasks in this nursery. The nursery will wait for all the
spawned tasks to complete. Note that if `run()` returns, your instance of your
extension will be destroyed. If you want your extension to run perpetually while
the server is live, ensure that `run()` never returns.
A short extension that spawns two tasks that will
log to the same common logger is as follows:

```python
from trio import sleep

class MyExtension(Extension):
   async def first_task(self, logger):
      while True:
         logger.info("First task")
         await sleep(2)

   async def second_task(self, logger):
      while True:
         logger.info("Second task")
         await sleep(3)

   async def run(self, app, configuration, logger):
      async with self.use_nursery():
         self.run_in_background(self.first_task, logger)
         self.run_in_background(self.second_task, logger)
```
# Accessing core server components from an extension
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
# About the aimotionlab extension
The AIMotionlab extension is responsible for several SZTAKI related features. You can read about each in its own wiki page:
- Parsing the pose of non-uav objects (not found in `app.object_registry`), and broadcasts them to the crazyflies: [Broadcasting passive objects' pose to the crazyflie drones](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/Broadcasting-passive-objects'-pose-to-the-crazyflie-drones)
- Provides a TCP interface to send commands to uavs from scripts: [TCP Server](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/TCP-Server)
- Handles controller switches during skyc shows, which is a part of [extending the Skyc file's functionality](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/Changes-from-stock-Skybrush)