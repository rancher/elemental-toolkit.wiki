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

This selects all the images in all the regions that aren't containing "6.0" in the name and deletes the imageID/snapshotID of each of them:

```bash
regions=( $( aws ec2 describe-regions | jq '.Regions[].RegionName' -r ) )

for reg in "${regions[@]}"; do
  	echo "Region $reg"
	for i in $(aws ec2 describe-images --filters 'Name=description,Values=cOS*' --region $reg | jq '.Images[] | select(.Name | contains("6.0") | not ) | [.ImageId, .BlockDeviceMappings[0].Ebs.SnapshotId, .Name]' -rc); do
		imageID="$(echo $i | jq '.[0]' -r)"
		snapshotID="$(echo $i | jq '.[1]' -r)"
		name="$(echo $i | jq '.[2]' -r)"
		echo "deleting $name AMI: $imageID - Snapshot: $snapshotID"
		aws ec2 deregister-image --region $reg --image-id $imageID
		aws ec2 delete-snapshot --region $reg --snapshot-id $snapshotID
	done
done
```