# Database API

    Status openDatabase(DbHandle hndl[1], char *filePath, uint32_t pathLen, Params *params);

Create/Open a database file using the <params> array of options.  Fill-in <hndl> with the database handle.  If the database doesn't exist, it will be created from the <filePath> specified.  The database will contain the names, specifications, and options for all collection and index files that make up the database.  This allows deployment of a single file to instantiate an initial copy of the database in a new location.

    Status openDocStore(DbHandle hndl[1], DbHandle dbHndl[1], char *name, uint32_t nameLen, Params *params);

Create/Open a document collection file within the database <dbHndl> using the <params> array of options.  Fill-in <hndl> with the document collection file handle.  The docStore name and creation options are added to the database.  The docStore file name is constructed by concatenating a dot and the docStore name onto the database <filePath>.

    Status createIndex(DbHandle hndl[1], DbHandle docHndl[1], ArenaType type, char *name, uint32_t nameLen, void *keySpec, uint16_t specSize, Params *params);

Create/Open an index file under the docStore using specified index <type>, a key specification, and the <params> array of options.  The index file name is constructed by concatenating a dot and the index name onto the docStore file path.  When the keys for a document are needed, the user supplied keyGenerator function is called with a key assembly buffer, the collection document, and the key specification object.  The index <type> is either btree or ARTree.

     Status createCursor(DbHandle hndl[1], DbHandle idxHndl[1], ObjId txnId, char direction);

Create new cursor over the given index.  <txnId> is specified when the cursor is operating under an active transaction.