Here are listed some notes on repositories maintenance.

## Restoring snapshots

```
#!/bin/bash
REPO=$1
TAG=$2

if [ -z "$REPO" ]; then
	echo "Missing repo. Usage $0 <repo> <snapshot_tag>"
	exit 1
fi

if [ -z "$TAG" ]; then
	echo "Missing snapshot tag. Usage $0 <repo> <snapshot_tag>"
	exit 1
fi

rm -rf repopack src.tar
luet util unpack $REPO:$TAG repopack
mkdir newindex
mv repopack/*.yaml newindex/repository.yaml
tar -cvf src.tar -C newindex/ .
luet util pack $REPO:repository.yaml src.tar output.tar
docker load -i output.tar
echo "Now you can push $REPO:repository.yaml"
```