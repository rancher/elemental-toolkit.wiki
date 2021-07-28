## List all cOS images

`aws ec2 describe-images --filters 'Name=description,Values=cOS*'`

## Filter cOS by version

Selecting all images that contains "6.0" in the name:

`aws ec2 describe-images --filters 'Name=description,Values=cOS*' | jq '.Images[] | select(.Name | contains("6.0") ) | .ImageId' -r`

Inverse:

`aws ec2 describe-images --filters 'Name=description,Values=cOS*' | jq '.Images[] | select(.Name | contains("6.0") | not ) | .ImageId' -r`

Get snapshotID and ImageID for each one of them:

`aws ec2 describe-images --filters 'Name=description,Values=cOS*' | jq '.Images[] | select(.Name | contains("6.0") | not ) | [.ImageId, .BlockDeviceMappings[0].Ebs.SnapshotId]' -rc`

## Deleting AMI and snapshots

This selects all the images that aren't containing "6.0" in the name and deletes the imageID/snapshotID of each of them:

```bash
for i in $(aws ec2 describe-images --filters 'Name=description,Values=cOS*' | jq '.Images[] | select(.Name | contains("6.0") | not ) | [.ImageId, .BlockDeviceMappings[0].Ebs.SnapshotId]' -rc); do
	imageID="$(echo $i | jq '.[0]' -r)"
	snapshotID="$(echo $i | jq '.[1]' -r)"
	
	echo "deleting AMI: $imageID - Snapshot: $snapshotID"
	aws ec2 deregister-image --image-id $imageID
	aws ec2 delete-snapshot --snapshot-id $snapshotID
done
```