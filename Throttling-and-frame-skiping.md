## Throttling and frame skiping

Sometimes it worth not to run motion detection on every single frame comming from camera. For example if you have bunch of different cameras and all of them gives 30 fps, then it can be too much for your system. Moreover, if you don't track fast moving objects, and just want to track people and pets, than then there is no real need for high fps detection. Detection few time per second is totally enought.

Here comes the throttling system. There are 3 variables that you can configure: 

    global:
      ...
      frame_skip: 5 # how many frames to skip from original video source
      throtling_min_mem_size: 16 # [MB]
      throtling_max_mem_size: 32 # [MB]
      ...

* frame_skip - How many frames will be skipped. (i.e. if you have 20 fps and want to run detection 4 times per second, then just set frame_skip=5)
* throtling_min_mem_size - detected frames located in temporar memory folder (by default /dev/shm/sxvrs) If total size of all frames for given recorder will exceed <throtling_min_mem_size>, this means that your system is not fast enought and can't process all frames. At this point application will start increase <frame_skip> value manually, to try to reduce incoming frames.
* throtling_max_mem_size - this is the maximum available memory for recorder. If it exceed, the new detections will not be run




