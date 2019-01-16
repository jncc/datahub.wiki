Writing
--------

The client needs to own the ID of a **search document** (an index entry). It will essentially be the Datahub asset ID or the Umbraco Website page ID.

The only way to write to the Search service will be to post a message to an SQS queue endpoint.

- Umbraco website (.NET SQS extended client)
- Topcat Robot (.NET SQS extended client)
- SAC microsite (use standard SQS client in Node)
- MHC microsite (use standard SQS client in .NET)

### Upsert ###

    {
        verb: "upsert",
        index: "test",
        document: { // the search document }
    }

### Delete ###

    {
        verb: "delete",
        index: "test",
        document: { id: "123456789" }
    }


Batching can be done just by using a loop.

Datahub
-------
The Datahub records will be written by the Topcat robot.

We need to:
Delete all the "child" entries from the index (ES delete by query, where parent_id = assetId) 
... more

