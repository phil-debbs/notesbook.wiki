* It's a NETWORK DRIVE you can attach to your instances while they run
* It allows your instances to persist data even after their termination
* They can only be mounted to ONE instance at a time
* They are bound to a specific AZ
* Think of it as a network USB stick or drive
* You cannot delete an EBS while it is attached to an instance, unless you detach.

### EBS Snapshots

* A backup of your EBS at a point in time.
* Not necessary to detach volume to do snapshot, but recommended.
* Can be copied across AZs or Regions and then restored in that AZ or region.
* NOTE: you must copy to the destination AZ or region first, before you can restore!

### Snapshot Features

1. EBS Snapshot Archive
 * Move to an archive tier
 * Takes within 24 to 72 hrs to restore from archive
2. Recycle Bin for Snapshot
 * Setup rules to retain snapshots (1 day to 1 year) for recovery in case of accidental deletion
3. Fast Snapshot Restore (FSR)
 * Force full initialization of snapshot to have no latency on first use. 