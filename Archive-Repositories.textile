An "ArchiveRepository":http://netflix.github.io/Nicobar/javadoc/com/netflix/nicobar/core/persistence/ArchiveRepository.html is a collection of script archives. Basic archive CRUD actions can be performed on a repository, and the repository offers some conveniences for getting a compact summary of the repository for reporting purposes.

Nicobar comes out of the box with three archive repositories.

1. "PathArchiveRepository":http://netflix.github.io/Nicobar/javadoc/com/netflix/nicobar/core/persistence/PathArchiveRepository.html turns a directory hierarchy of "PathScriptArchive":http://netflix.github.io/Nicobar/javadoc/com/netflix/nicobar/core/archive/PathScriptArchive.html entries into a repository. 
1. "JarArchiveRepository":http://netflix.github.io/Nicobar/javadoc/com/netflix/nicobar/core/persistence/JarArchiveRepository.html turns a directory containing "JarScriptArchive":http://netflix.github.io/Nicobar/javadoc/com/netflix/nicobar/core/archive/JarScriptArchive.html entries into a repository
1."CassandraArchiveRepository":http://netflix.github.io/Nicobar/javadoc/com/netflix/nicobar/cassandra/CassandraArchiveRepository.html is an implementation of a repository where each Cassandra row is an archive, and the columns represent the archive metadata and content. This repository is provided by the `nicobar-cassandra` subproject and uses "Astyanax":https://github.com/Netflix/astyanax to interact with Cassandra.


