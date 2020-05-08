## Actions

When script detects any object, it is possible to take multiple actions on it. Actions can be defined per each recoding instance or globally. (Please note, that individual settings are always overrides global settings)

In general configuration of action block is following:

    global:
      ...
      actions:
        action_unique_name:
          type: ..
          ...
        another_action:
          type: ..
          ...
      ...

Action names in yaml file must be unique. Each action must have a type property.
 Current version supports following types of actions:
- copy
- move
- email
- painter
- log

Some of the actions have their own special parameters (they will be decribed bellow). In same time all of the actions have some common parameters, desribing on which object it should be taken, on which area of the image, the minimum score of detected object and so on..

### Common parameters are following:

    global:
      ...
      actions:
        action_name:
          type: ..
          ...
          # area - is a list of dots decribing some polygon. If object appears inside this polygon, then action will be triggered
          area: [[50,150], [200,1050], [1600,1050], [600,150]]
          # objects - the list of the object labels to be detected
          objects: 
            - person
            - car
            - bicycle
          score: 50 # [%]- minimum number of score to trigger the action 
          use_memory: False # If you want to not trigger action for same object, set this to True. Default value is False

### Actions: **copy** and **move**

These actions run copy/move operation for the file.

Here you need to define source and target file names:

    global:
      ...
      actions:
        action_name:
          type: copy
          file:
            source: "{filename}"
            target: "/mnt/path/{datetime:%Y-%m-%d}/{name}_{datetime:%Y-%m-%d_%H%M%S}"
      ...

### Action: **painter**

This action will run painter script. It will draw boxes arround detected objects

Here you can define brush_size, output jpeg_quality, source and target file names.
By default original filename will be used.

    global:
      ...
      actions:
        action_name:
          type: painter
          brush_size: 2
          jpeg_quality: 90
          file:
            source: "{filename}"
            target: "{filename}"
      ...

### Action: mail

This action can send you email

    global:
      ...
      actions:
        action_name:
          type: mail
          user: your_smtp_account
          password: your_password
          subject: "Object detected: {recorder_name}"
          mail_from: {recorder_name}
          mail_to: receiver@gmail.com
      ...

### Action: log

It is possible to save some text logs (For example you can wrtie some details of object detection for your snapshots).

    global:
      ...
      actions:
        action_name:
          type: log
          file:
            target: "/mnt/path/{datetime:%Y-%m-%d}/{name}_{datetime:%Y-%m-%d_%H%M%S}.info"
      ...


## Usefull examples of actions

### Save last_object.jpg
If you want to take snapshot of the latest detected object, you can write down this action 

    global:
      ...
      actions:
        action_last_object:
          type: copy
          file:
            target: "{storage_path}/last_{object_class}.jpg"
          objects:
            - person
            - car
            - bicycle
      ...

In case person, car or bycicle will be detected, this will create files: last_person.jpg, last_car.jpg, last_bicycle.jpg 