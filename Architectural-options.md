## Data store

### 1. Use RavenDB
- Raven has many issues. In some ways I regret using it for Topcat. I would probably not use it for a greenfield project.
- However we are not replacing it in Topcat, and using Topcat as the CMS for Datahub commits us to using Raven into the foreseeable future as something we need to support.
- In terms of technology strategy, we seem to have drifted back to Windows (or at least .NET stack) for the JNCC website, Umbraco, MHC, etc.
- Much experience and code can be reused. Topcat can be used as a reference implementation.
- Not suggesting we try to share code Topcat source code in any way.
- By far the quickest path to implementation.
- Search UI (very time-consuming to write) and tag filtering in particular are solved-problems.
- Raven feels like has a number of problems - I often wish I was using SQL Server or something easier to use. Somehow I don’t fully “trust” it (although it’s never actually let us down).
- High profile products like Octopus Deploy moved away from Raven.
- However the Raven company  / team still appears to be expanding.
- Raven has a recent significant upgrade (version 4; Topcat is on 3.5) which appears to address some of the usability issues and makes it cross-platform.
- Raven has a new "ETL" feature which is built essentially for exactly what we want to do. https://ravendb.net/docs/article-page/4.0/csharp/server/ongoing-tasks/etl/basics#why-use-etl

### 2. Use SQL Server
- High adoption and understanding within JNCC - solving by far the biggest problem with Raven or other “nonstandard” DB. On the other hand there's no plans for manual interaction or csv imports etc if we're pushing data via Topcat, so it is not as big of a win.
- Many types of queries easier to write than in NOSQL databases.
- We can use LINQ, fast development
- How to do Search? - probably need another app sitting on top of it to do lucene indexing
- Need to pay if over 10GB - how big will the datahub be?
- IT will support it

### 3. Use another DocumentDB
- We haven’t used much new technology in the last year or so
- As a developer I would love to use a new database
- This approach will cost the most dev time. Learning to use a new database is not trivial.
- How to do Search?

## HTTP layer
- If we use RavenDB or SQL Server, it would be easiest to use .NET core web api.
- If not, we could use a Node server.

## Front end
Even if we use RavenDB and use Topcat code as a reference, the UI framework should probably not be Angular 1. Discuss.

