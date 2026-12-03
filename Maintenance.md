# How to maintain
To update templates, follow these steps.

## Dart package
1. Update Flutter version with `FVM` .
```console
$ fvm use <flutter_version>
```

2. Overwrite package files.
```console
$ fvm dart create --template package <template_name>
```

3. Overwrite package files.
```console
$ fvm dart pub upgrade --major-versions
```

4. Update version in `brick.yaml` .
```yaml
version: x.y.z+v{{ major }}.{{ minor }}
```

5. Add a tag and push to remote.
```console
$ git tag dart-v<major>.<minor>
```

## Flutter plugin
1. Update Flutter version with `FVM` .
```console
$ fvm use <flutter_version>
```

2. Overwrite plugin files.
```console
$ fvm flutter create --org com.github.nagakuta --template plugin --platform android,ios,web <template_name>
```

3. Overwrite plugin files.
```console
$ fvm flutter pub upgrade --major-versions
```

4. Update version in `brick.yaml` .
```yaml
version: x.y.z+v{{ major }}.{{ minor }}.{{ patch }}
```

5. Add a tag and push to remote.
```console
$ git tag flutter-v<major>.<minor>.<patch>
```
