# LIFE - Light Insertion File systEm

Group project by [Harena002](https://github.com/Harena002), [riwanou](https://github.com/riwanou) and [benoit-desplaces](https://github.com/benoit-desplaces), for the Linux kernel programming course at Sorbonne Université (2024). It extends [ouichefs](https://github.com/rgouicem/ouichefs), a simple educational filesystem for Linux.

Normally, to insert text in the middle of a file, a program has to rewrite everything after it. Here, the filesystem does the insertion: a write adds a block in the middle of the file, and the rest doesn't move.

## What we did

- **Insertion**: `write` inserts data instead of overwriting it, and `read` handles blocks that are not full
- **Block sizes**: the size of each block is stored next to its number, in the index block of the file
- **Defragmentation**: an ioctl merges the partial blocks when there are too many
- **Debug**: ioctls to print the blocks of a file, and sysfs files to change the read and write functions
- **Tests and benchmarks**: in [`src/user`](src/user)

Our choices and results are explained in the [report](report.pdf) (in French).

This is what the demo prints when inserting in the middle of a file, then after more text at the end and a defragmentation:

```
0: block with id 257 and size 30:
        Ceci est le debut de la demo!\n

0: block with id 257 and size 22:
        Ceci est |Intrusion!\n|
1: block with id 258 and size 21:
        le debut de la demo!\n

0: block with id 257 and size 99:
        Ceci est |Intrusion!\n|le debut de la demo!\n\0\0...\0Apres la fin du fichier!\n
```

Inserting 1 MB near the start of a 2 MB file takes 20 ms, and 58 ms when the program moves the data itself (in a QEMU virtual machine).

## Run the demo

This needs a virtual machine with a 6.5.7 kernel, and the `share` folder mounted on `/share`.

```bash
mkdir -p share
make KERNELDIR=<path to the kernel>
make img
# in the virtual machine
/share/run.sh
```

The tests and benchmarks can be enabled at the top of `run.sh`.

The rest of this README is about the original ouichefs.

## Summary
- [Usage](#Usage)
- [Design](#Design)
- [Roadmap](#Roadmap)

## Usage
### Building the kernel module
You can build the kernel module for your currently running kernel with `make`. If you wish to build the module against a different kernel, run `make KERNELDIR=<path>`. Insert the module with `insmod ouichefs.ko`.

This code was tested on a 6.5.7 kernel.

### Formatting a partition
First, build `mkfs.ouichefs` from the mkfs directory. Run `mkfs.ouichefs img` to format img as a ouiche_fs partition. For example, create a zeroed file of 50 MiB with `dd if=/dev/zero of=test.img bs=1M count=50` and run `mkfs.ouichefs test.img`. You can then mount this image on a system with the ouiche_fs kernel module installed.

## Design
This filesystem does not provide any fancy feature to ease understanding.

### Partition layout
    +------------+-------------+-------------------+-------------------+-------------+
    | superblock | inode store | inode free bitmap | block free bitmap | data blocks |
    +------------+-------------+-------------------+-------------------+-------------+
Each block is 4 KiB large.

### Superblock
The superblock is the first block of the partition (block 0). It contains the partition's metadata, such as the number of blocks, number of inodes, number of free inodes/blocks, ...

### Inode store
Contains all the inodes of the partition. The maximum number of inodes is equal to the number of blocks of the partition. Each inode contains 40 B of data: standard data such as file size and number of used blocks, as well as a ouiche_fs-specific field called `index_block`. This block contains:
  - for a directory: the list of files in this directory. A directory can contain at most 128 files, and filenames are limited to 28 characters to fit in a single block.
  
![directory block](docs/dir_block.png)
  - for a file: the list of blocks containing the actual data of this file. Since block IDs are stored as 32-bit values, at most 1024 links fit in a single block, limiting the size of a file to 4 MiB.

![file block](docs/file_block.png)

### Inode and block free bitmaps
These two bitmaps track if inodes/blocks are used or not.

### Data blocks
The remainder of the partition is used to store actual data on disk.

### Data structure relations in the Linux kernel
![Linux VFS](docs/vfs_struct_relations.png)

## Roadmap
### Current features
#### Directories
- Creation and deletion
- List content
- Renaming

#### Regular files
- Creation and deletion
- Reading and writing (through the page cache)
- Renaming

### Future features
- Hard and symbolic link support
