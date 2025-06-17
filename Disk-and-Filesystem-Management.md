### Partitioning Requirements

You should allocate at minimum **25GB** of space for your new system. The partitioning process varies by current operating system:

**On Windows:**
- Use Disk Management to shrink existing partitions
- For complex operations, use DISKPART to handle EFI partitions
- Create sufficient unallocated space for Linux installation

**On Linux:**
- Use GParted for partition management
- May require booting from a Ubuntu live USB for partition modifications
- Download Ubuntu ISO and create bootable USB with Rufus

### Partition Structure

Create the following essential partitions:
- `/boot` - Boot partition
- `/swap` - Swap partition  
- `/` - Root partition

### Filesystem Options

Four main filesystem types are available:
- **Ext4** - Traditional and reliable
- **Btrfs** - Modern with snapshots and compression
- **XFS** - High-performance for large files
- **OpenZFS** - Advanced features with data integrity

---