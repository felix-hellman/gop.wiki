# Packages

## Creating a new package

### Structure

Gop requires you to follow a specific structure, mostly due to gd script being very path dependent
```yaml
manifets.yaml
pkg:
  author-dependency
```

This structure also needs to be reflected in the manifest.yaml file

```yaml
project:
  package:
    name: dependency
    author: author
    version: version
  repository:
  - path: https://gop.shrimpray.com
```

## Publishing a package

### Public Package - Quickstart Guide

```bash
gop login
gop init --author=username --name=package-name --version=0.0.1
mkdir -p pkg/username-package-name
echo "extends Node2D" > ./pkg/username-package-name/HelloWorld.gd
echo "func _ready():" >> ./pkg/username-package-name/HelloWorld.gd
echo "	print("Hello world!") >> ./pkg/username-package-name/HelloWorld.gd
gop generate-key-pair #Assuming you don't have any related keys
gop upload-key --key-file=./public-key.pem
gop package --key-file=./private-key.pem
```

### Private Github Package - Quickstart Guide

*Private Github Packages Does not Support Versioning*

Make a private repository in Github and follow the project structure needed for gop to work
That's it.
