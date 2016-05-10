# Releasing a new version

```sh
$ edit CZPhotoPickerController.podspec
# set the new version to 0.0.1
# set the new tag to 0.0.1
$ pod lib lint

$ git add CZPhotoPickerController.podspec && git commit -m "Release 0.0.1."
$ git tag '0.0.1'
$ git push --tags

$ pod trunk push CZPhotoPickerController.podspec
```

Resources: [Making a CocoaPod](https://guides.cocoapods.org/making/making-a-cocoapod.html) guide.