
The [[HostManagementService]] provides an asynchronous API for backup/restore the document index, through internal document index service requests.

# Backup

Send a PATCH `BackupRequest` request to `/core/management`.

`BackupRequest`:
- `kind`:
  specify `com:vmware:xenon:services:common:ServiceHostManagementService:BackupRequest`
- `destination`:
  URI with `http/https` scheme or `file` scheme with local file or directory are supported.
  When `http/https` is specified, destination is expected to accept PUT request with range header.
  The PUT request contains a zip file that contains files used by document index service.
- `backupType`: `ZIP`, `DIRECTORY`, and `STREAM` is supported.  
  `ZIP` is default and generates a zipped backup local file.  
  `DIRECTORY` is supported for a local directory and performs incremental backup.  
  `STREAM` is for `http/https` destination. zipped content will be sent to the destination as PUT requests.


In the request body, `kind` and `destination` are required parameters.

*NOTE:*  
For backward compatibility, currently `backupType` parameter is optional and default to `ZIP` if not specified.
However, it is recommended to always explicitly specify this parameter since it may become required parameter in future.


Sample:

```shell
> curl -X PATCH -H "Content-Type: application/json" -d '
{
  "kind": "com:vmware:xenon:services:common:ServiceHostManagementService:BackupRequest",
  "destination": "file:/var/backup/xenon-backup.zip",
  "backupType": "ZIP"
}
' http://localhost:8000/core/management
```

## Incremental Backup

When `backupType=DIRECTORY` and local directory is specified in `destination`, it will perform incremental backup.  
Incremental backup only copies new files and deletes unused index files in new snapshot to the destination directory.  
Each incremental backup operation updates the contents of the directory to reflect the most recent state of the index.

For example, when backup is performed first time, it will simply add all index files into the destination directory.
Since index files are immutable, when next backup is performed pointing to the directory that contains previous backup files, it will copy ONLY newly created index files and remove unused files.



Sample:

```shell
curl -X PATCH -H "Content-Type: application/json" -d '
{
  "kind": "com:vmware:xenon:services:common:ServiceHostManagementService:BackupRequest",
  "destination": "file:/var/xenon-backup/",
  "backupType": "DIRECTORY"
}
' http://localhost:8010/core/management
```


# Restore

Send a PATCH `RestoreRequest` request to `/core/management`.  
**NOTE:** you **MUST** restart the service host that processed the restore request.

`RestoreRequest`:
- `kind`:
  specify `com:vmware:xenon:services:common:ServiceHostManagementService:RestoreRequest`
- `destination`:
  URI with `http/https` scheme or `file` scheme with local file or directory are supported.
  When `http/https` is specified, it is expected to accept GET requests from target xenon host with
  range header, and return a zip file that contains files used by document index service.

Sample:

```shell
> curl -X PATCH -H "Content-Type: application/json" -d '
{
  "kind": "com:vmware:xenon:services:common:ServiceHostManagementService:RestoreRequest",
  "destination": "file:/var/backup/xenon-backup.zip"
}
' http://localhost:8000/core/management
```


## Time Snapshot Boundary

When `timeSnapshotBoundaryMicros` parameter is specified in restore request, recovered data will not have documents updated after the specified time. This will make point in time recovery available from the backup.

## Restore and HostID

When documents are restored on new node, they still keep old `hostId` as their `documentOwnerId`.
This, in general, doesn't cause any issues, however, it will have a problem for migration.  
Detail is documented [here](./Side-by-Side-Upgrade#migration-and-hostid).

To prevent skipping documents due to owner mismatch at migration, we recommend setting same hostId on the new node.
(e.g: `--id=<old node id>` for host startup argument)

# In-memory document index

`InMemoryLuceneDocumentIndexService` is an opt-in service to store document index in memory.  
`LuceneDocumentIndexBackupService` works for both file-based and in-memory based document index services.

To perform backup/restore to in-memory document index service, backup service needs to be initialized with in-memory index service, and register it to the host. (In example below, it uses `ServiceUriPaths.CORE_IN_MEMORY_DOCUMENT_INDEX_BACKUP` for convenience, but not limited to)


## Starting in-memory related services

```java
host.addPrivilegedService(InMemoryLuceneDocumentIndexService.class);

InMemoryLuceneDocumentIndexService inMemoryIndexService = new InMemoryLuceneDocumentIndexService();
LuceneDocumentIndexBackupService inMemoryIndexBackupService = new LuceneDocumentIndexBackupService(inMemoryIndexService);

host.startService(Operation.createPost(host, ServiceUriPaths.CORE_IN_MEMORY_DOCUMENT_INDEX), inMemoryIndexService);
host.startService(Operation.createPost(host, ServiceUriPaths.CORE_IN_MEMORY_DOCUMENT_INDEX_BACKUP), inMemoryIndexBackupService);
```

## Backup

When requesting a backup, specify `backupServiceLink` in request.

```shell
> curl -X PATCH -H "Content-Type: application/json" -d '
{
  "kind": "com:vmware:xenon:services:common:ServiceHostManagementService:BackupRequest",
  "destination": "file:/var/backup/xenon-backup.zip",
  "backupType": "ZIP",
  "backupServiceLink": "/core/in-memory-document-index-backup"
}
' http://localhost:8000/core/management
```

## Restore

To restore, specify `backupServiceLink` in request.

```shell
> curl -X PATCH -H "Content-Type: application/json" -d '
{
  "kind": "com:vmware:xenon:services:common:ServiceHostManagementService:RestoreRequest",
  "destination": "file:/var/backup/xenon-backup.zip",
  "backupServiceLink": "/core/in-memory-document-index-backup"
}
' http://localhost:8000/core/management
```

When it is restoring to the in-memory index service, host restart is not required.  
If you restart the host, in-memory data will be cleared.


# Backup/Restore Guideline

To decide backup/restore strategy, following items need to be considered:

- Quorum size (full or not)
- Node-selector (default(all) or others(3x,1x,etc))
- `ON_DEMAND_LOADING` services

The simplest strategy is to backup every node and restore to each node using same hostId used in previous environment.
This strategy should work all the cases.

Also, backup/restore only applies to `PERSISTENCE` option enabled services.


## Quorum size

Quorum size of the node-group is a factor for taking backup. If you can temporarily set up the node-group to full quorum, you may able to take a backup from any single node.


## Not full quorum
If you can temporarily set the node-group to full quorum, update the quorum to full, then wait for synchronization to finish. This way, each node will have full data populated, you can take backup same as full quorum node-group(restrictions apply and see details in the next section for how to take backup in full quorum). Once backup is performed, you can put back the quorum to original value.

If quorum cannot be changed, it needs to take backup from each host, and restore to each host that has specified same host id previously used.

*Example-1*  
Host-A,B,C is a quorum=2 node-group.
Temporarily I updated the quorum to full(3), and waited synchronization to finish.
Now, I take a backup from Host-A, then put back quorum=2.
Restore can be done same as the case with full quorum.

*Example-2*  
Host-A,B,C is a quorum=2 node-group.
I took backup from each node. Create a new node-group with same host ids Host-A,B,C, then restore backup to each node.


## Full quorum
When full quorum is used(and default node-selector(all) for all services and no ODL services), each node will have all data; Therefore, backup can be taken from any node.

If this is a single node environment, to restore, the new node needs to have the same hostId which is previously used.

For multi node environment, it can be restored to one of the node in the new environment.
Once it is restored and restarted, new empty nodes can join to the restored node. The join event triggers synchronization. Once synchronization finishes, all data will be populated to all other nodes.
The new nodes can have any hostIds.
If new hostIds are used, synchronization increments epoch and new hostId will be set as document owner, including the restored node.

*Example*  
Host-A,B,C is a full quorum node-group. I took a backup from Host-A.
I started a new empty Host-A' in single node. Restored the backup and restarted the Host-A'.
Now I join new two empty nodes Host-B' and Host-C' to Host-A'.
Once synchronization is finished, all documents are populated to all nodes with new document owner ids.


# Node Selector

If one of your persistent services uses non default node-selector(e.g.: 3x, 1x, or custom node selector), then each node will not hold all data. In this case, every node needs to be backed up independently and restored using previously used hostId.


# `ON_DEMAND_LOADING` services

For ODL services, synchronization happens only when they are accessed.

If full backup/restore(from/to all nodes) with same hostIds is performed, each node contains exactly same data in old environment, then no further action is required.  
If restore is performed on partial nodes or have different hostIds, then it needs to access each ODL services in order to trigger on-demand sync that distributes the data to other nodes; otherwise, if the restored node dies, data will be lost. Also, this ODL synchronization process will recalculate document ownership which is needed for migration.


## When backup is taken from single node

- Restore the same backup file to all new nodes that use same hostIds in previous environment
- Restore to single node, then join empty new nodes, and manually access ODL services to trigger synchronization.  
  For example, you can issue `LocalQueryTask` to the restored node to get all ODL services, then issue GET to each of them. This way, each ODL service will be synchronized to the new environment.
  
## When backups are taken from each node

-  Restore each node with hostId used in old environment.
