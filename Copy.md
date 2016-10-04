# Copy

## About
This tools enables migrating data from one point to the other (you can move collections to a second database, or even in the same database, cloning them with a different name). In order to pick the collections to be copied you can use a `Mask`  string using `*` as the wildcard. Using it as "*" means all collections, where as using it such as "Products*" means all collections whose name starts with "Products".

Each "Migration" request is processed on it's own thread (up to CPU-Cores * 2 threads), leading to a much faster processing of the data. Since MongoDB issues "Collection-Level" locks when writing data, each "Migration" of data won't affect each other.

Have in mind that all the parameters (below) can either be set at the App.Config file or be passed through CLI (standard args[] ). If a given parameter is found on both (CLI and App.Config file) the CLI will overwrite the one read from the App.Config. 

## Parameters

* -source-auth-database : Authentication database used on the source server

* -source-server : Address of the source server (format is => IP_ADDRESS:PORT)

* -source-database : Database name of the source server

* -source-username : Username of the source database

* -source-password : Password of the source database

* -target-auth-database : Authentication database used on the target server

* -target-server : Address of the target server (format is => IP_ADDRESS:PORT)

* -target-database : Database name of the target server

* -target-username : Username of the target database

* -target-password : Password of the target database

* -collections : Mask string to list the collections to be copied

* -target-collection : This should only be used on cases where you want to either DUPLICATE a collection (make a copy of it with a different name) or append data from one collection to another. `IMPORTANT`: Have in mind that only ONE collection can be specified when the -target-collection parameter is also specified. It was implemented like this to avoid accidental errors and data corruption. (E.G: if you pass "*" as the collections parameter, you can't specify a target, but if you pass "Products_2015" as the source collection name, you can specify a target to receive the data from this source collection).

* -copy-indexes : Indicates whether the collection indexes must be copied aswell or not (it not received, the indexes won't be copied)

* -copy-indexes-before : In case the indexes should be copied, this parameter specifies whether the indexes should be created on the target collection BEFORE the data starts to be added (or after). `True` is advised if the collection to be copied is big in records (or have too many indexes).

* -skip-count : If set to false (default) a `count` operation will be fired on the source collection. This will allow the code to keep track of it's progress and update the user as each copy is executed. If this is set to `True` an arbitrary number of 1MM records will be used to track the progress.

* -insert-batch-size : Size of each batch of records that will be inserted in the target database. Defaults to `1000` records per batch. InsertBatch operation is always used to ensure maximum speed and minimum lock time.

* -threads : Maximum number of threads used on the copy (each collection will only be copied on one thread at a time). Defaults to `CPU CORES * 2` .

* -skip-existing : If set to `True` the code will SKIP any collection that already exists at the TARGET. So, if a given collection with name `XYZ` exists on both Source and Target, it will be skipped. Defaults to `False`. If set to `False` any data will be copied to the target collection, even if it already exists prior to the copying.

* -refresh-object-id : Defaults to `False`. If set to `True` the code will delete the object id from the current object, and generate a new one, using the default `ObjectId.NewId()` method from the MongoDriver.

* -drop-collections : If received will force each TARGET collection to be droped prior to being updated. This should be used when you want the target collection to be empty before the copy operation kicks in

## Examples of Usage

The examples below assume that all the addresses and credentials are already set on the App.Config (to avoid having to pass them as args)

* Copying Full Database

>MongoCopy.exe -collections "*"

* Copying Full Database, droping the target before

>MongoCopy.exe -collections "*" -drop-collections

* Copying Full Database with Indexes (Creating Indexes before the data copying of each collection)

>MongoCopy.exe -collections "*" -copy-indexes true -copy-indexes-before true

* Copying collection "Products_2015" to a backup called "Products_2015_BKP"

>MongoCopy.exe -collections "Products_2015" -target-collection "Products_2015_BKP" -copy-indexes

* Copying All Collections Matching the Mask "Products*" but skipping the ones that already exist on the target database

>MongoCopy.exe -collections "Products*" -skip-existing true