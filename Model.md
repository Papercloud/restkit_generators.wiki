A `_ModelName` class is generated with all the properties that your Serializer of the same name exposes, plus a Core Data entity is added.

```
rails g rest_kit:model ModelName --ios-path=../path/to/ios/project/dir
```

A `ModelName` class is also created if it doesn't already exist. If you create your own file named ModelName within your project directory, and re-run the generator, the auto-generated one will be removed.

## Options

- `--ios-path=../path/to/ios/project/dir` allows you to specify the path to your iOS project.
- `--data-model-path=../optional/path/to/xcdatamodel` allows you to specify the path to an existing core data model contents file, usually for your most recent version.