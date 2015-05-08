## Start Up

First time to configure cassandra claster run **http://localhost:8080/system/setup/**.

## Text files use cases

### To upload a custom text file that can be used as input to compression or search algorithms

You can upload a file at the compression service using the follwing api method: 

`http://localhost:8080/files/upload/?path=%path_to_local_file%&fileType=%some_file_type%&contentType=%content_type%`,
where
* **path** is absolute path to a local file that contains a text([examples of files](https://github.com/jaamal/overclocking/tree/master/sources/Tests/testFiles)), 
* **fileType** is a structure of the file. There are two supported structures: 
    1. **Dna** (contains additional meta information about dna sequence that filtered before running an algorithm, [exmaple](https://github.com/jaamal/overclocking/blob/master/sources/Tests/testFiles/simpleDNA.txt)), 
    2. **Text** (a plain text, [example](https://github.com/jaamal/overclocking/blob/master/sources/Tests/testFiles/simpleDNA_clean.txt))
* **contentType** is a type of the file content. There are two supported content types:
    1. **PlainText** (a plain text, [exmaple](https://github.com/jaamal/overclocking/blob/master/sources/Tests/testFiles/simpleDNA.txt)),
    2. **GZip** (a compressed text that unpacked before running an algorithm, [example](https://github.com/jaamal/overclocking/blob/master/sources/Tests/testFiles/AACR.gz))

**Use case example**:

1. The repository locates at /tmp/overclocking/, the cassandra and the compression service are running.
2. We run `http://localhost:8080/files/upload/?path=/tmp/overclocking/sources/Tests/testFiles/simpleDNA.txt&fileType=Dna&contentType=PlainText`
3. And get response like: File with id aaca3fba-e1dd-4421-bb21-c77b398a1683 from /tmp/overclocking/sources/Tests/testFiles/simpleDNA.txt of type Dna with content type PlainText successfully exported.
 
### To list text files (simple way of searching a text file)

`http://localhost:8080/files/info/?from=%page_number%&count=%page_size%`, where 
* **from** is a page number to list
* **count** is a page size

Defaults: http://localhost:8080/files/info/ is equivalent to http://localhost:8080/files/info/?from=1&count10.

**Use case example**:

1. We upload several files using `http://localhost:8080/files/upload/...`
2. We would like to search our files and run `http://localhost:8080/files/info/`
3. And get json response that contains meta information about files. For example, 

`[{"id":"07475441-fbdd-401b-8264-caabdd3b67bf","name":"AABT.gz","size":75709,"type":"Dna","contentType":"GZip"},{"id":"fileId1","name":"fileName1","size":1024,"type":"Unspecified","contentType":"PlainText"},{"id":"6f2fb848-605e-4c3a-bf27-db47a2c7bc46","name":"simpleDNA.txt","size":1973,"type":"Dna","contentType":"PlainText"},{"id":"fileId2","name":"fileName2","size":1024,"type":"Unspecified","contentType":"PlainText"},{"id":"fileId3","name":"fileName2","size":1024,"type":"Unspecified","contentType":"PlainText"},{"id":"aaca3fba-e1dd-4421-bb21-c77b398a1683","name":"simpleDNA.txt","size":1973,"type":"Dna","contentType":"PlainText"}]`

### To download a file content

You can simply run `http://localhost:8080/files/info/%file_id%` and donwload the file content that was uploaded with %file_id%.

***

## Algorithms running use cases

### To run compression algrorithm on a text file that already exists

1. Run `http://localhost:8080/task/run/?SourceId=%sourceId%&AlgorithmType=%algorithmType%`, where

    * **SourceId** is an id of a text file that can be found at the files list `http://localhost:8080/files/info/`
    * **AlgorithmType** is a type of an algorithm that you would like to run. The list of supported algorithms available [here](https://github.com/jaamal/overclocking/wiki/Supported-algorithms)

2. And get response with the task information. For example, `{"requestId":"08317c88-54e4-40c7-a095-3fb01b9fd304","state":"InProgress","message":""}`.

3. You can checkout the short tasks state by the link `http://localhost:8080/task/state/` and the full task state by the link `http://localhost:8080/task/state/?requestId=08317c88-54e4-40c7-a095-3fb01b9fd304`