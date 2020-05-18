## Watcher Memory

Application is able to remember detected objects. This prevents firing duplicate events for same object. Lets assume that someone parked a car infront of your camera. You will not be really happy to receive alarms every few seconds. This means, that we need to remember detected object and fire event only one time when this event first occures. Nevertheless there can be cases when we really want take some actions on every snapshot with detected object, no mater it is old or new one (For example we wnat to copy each detected snapshot to separate file). For all of such cases you can configure memory block in your yaml config file. 


There are only few options to configure Watcher Memory. First you need to configure how match time will the object be kept in memory after last detection, and how much new detected object's box area can vary from original one.

_Please note, that memory block can be configured per each recorder instance or globally_

    global:
      ...
      memory:
        remember_time: 600
        move_threshold: 0.05
      ...

After that, don't forget to configure some action and tell that it must use memmory

    global:
      ...
      actions:
        action_1:
          use_memory: True
          ...
      ...

This means that action will be triggered only if object is new (not in watcher memory)
