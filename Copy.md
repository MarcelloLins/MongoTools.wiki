# Migrate

## About
This tools enables migrating data from one database to another (even on different servers). The options available for this tool includes full database copy (collection by collection), copy from a list of collections or copy collections whose name matches a certain mask.

Each "Migration" request is processed on it's own thread (up to CPU-Cores * 2 threads), leading to a much faster processing of the data. Since MongoDB issues "Collection-Level" locks when writing data, each "Migration" of data won't affect each other.

## Parameters

* -h : Shows Help

* -full : Indicates that the whole database should be copied (This is exclusive with -collections and -collections-mask)

* -collections : Indicates that a list of collections to be copied will be received (This is exclusive with -full and -collections-mask)

* -collections-mask : Indicates that a mask will be received to match the collections names that should be copied (This is exclusive with -full and -collections)

* -copy-indexes : Indicates whether the collection indexes must be copied aswell or not (it not received, the indexes won't be copied)

* -drop-collections : If received will force each TARGET collection to be droped prior to being updated. This should be used when you want the target collection to be empty before the copy operation kicks in

## Examples of Usage

* Copying Full Database

>Migrate.exe -full

* Copying Full Database, droping the target before

>Migrate.exe -full -drop-collections

* Copying Full Database with Indexes

>Migrate.exe -full -copy-indexes

* Copying a List of Collections (with indexes)

>Migrate.exe -collections "collection1" "collection2" "awesomeCollection" -copy-indexes

* Copying a List of Collections (with indexes), droping each one before

>Migrate.exe -collections "collection1" "collection2" "awesomeCollection" -copy-indexes -drop-collections

* Copying All Collections that matches the mask "Products_Collection"

>Migrate.exe -collections-mask "Products_Collection"