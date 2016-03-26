# Register libraries to Private Spec

### Register Spec

```bash
pod repo add ROSiOS https://github.com/ros-ios/Specs.git
```

### Push to private spec

```bash
cd /path/to/repository
pod repo push ROSiOS <repo>.podspec --allow-warnings --verbose
```