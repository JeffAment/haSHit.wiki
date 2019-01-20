USAGE:

	hashit [options][command] /path/to/files (if no path is specified the current path is used)

OPTIONS:

	-r, --recursive		Traverses the directory and all of it's subdirectories recursively

	-q, --quiet	        Decreases verbosity

	-o, --overwrite		Overwrites existing .md5 files when using generate command

COMMANDS:

	generate	        Generates a checksum file for each file in the directory/directories

	check		        Checks files against their stored md5 hashes

	delete		        Deletes all checksum files in the chosen directory/directories

	deleteorphans		Deletes all orphaned checksum files in the chosen directory/directories

EXAMPLE COMMANDS:

	hashit -rq generate		        (Generates checksum files for every file in the current directory using the -r and -q options)

	hashit check /home/Samantha		(Checks files in Samantha's home directory against their corresponding checksum files, but does not recurse into subdirectories)

	hashit -r delete /home/pictures		(Deletes all checksum files in the pictures directory and all of its subdirectories)