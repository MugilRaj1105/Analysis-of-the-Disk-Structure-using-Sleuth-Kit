# Analysis-of-the-Disk-Structure-using-Sleuth-Kit
## AIM:
To analyze the disk structure of a given disk image using Sleuth Kit tools in Kali Linux.

## REQUIREMENTS
- **Operating System**: Windows 10/11 or Kali Linux
- **Tools**:  
  - [The Sleuth Kit for Windows](https://sleuthkit.org/)  
  - Optional GUI: [Autopsy Forensic Browser](https://www.autopsy.com/)
- **Test Data**: Disk image file (`disk.dd`, `disk.img`, `.E01`)

## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Disk] --> B[mmls - Partition Analysis]
    B --> C[fsstat - File System Metadata]
    C --> D[fls - File Listing]
    D --> E[icat - File Recovery]
    E --> F[Recovered Data / Metadata Report]
```
## DESIGN STEPS:
### Step 1:
- Obtain or create a disk image file (e.g., disk.dd) to analyze.
- Open the terminal in Kali Linux.

### Step 2:
Use Sleuth Kit tools like:
 - mmls → Examine the partition layout.
 - fsstat → View file system details.
 - fls → Get file listing.
 - icat → Recover files using inode numbers.
### Step 3:
Interpret the output to understand:
 - Partition table layout
 - File system metadata (block size, creation time, etc.)
 - Deleted and allocated files
 - Inode-based file recovery

## PROGRAM:
Sleuth Kit Disk Analysis Commands
### Partition Analysis
```bash
mmls disk.dd
```
### File System Metadata
```bash
fsstat -o 2048 disk.dd
```
### File Listing
```bash
fls -o 2048 disk.dd
```
### File Recovery
```bash
icat -o 2048 disk.dd 4 > recovered_file.txt
```
- Recovers the file associated with inode 4.
## SAMPLE WORKFLOW (Windows)
```bash
# Step 1: View partitions
mmls.exe C:\forensics\disk.dd

# Step 2: View file system details
fsstat.exe -o 2048 C:\forensics\disk.dd

# Step 3: List files
fls.exe -r -o 2048 C:\forensics\disk.dd

# Step 4: Recover a file
icat.exe -o 2048 C:\forensics\disk.dd 6 > C:\forensics\image.jpg
```
## OUTPUT:
Disk Structure Analysis Results
<img width="625" height="410" alt="image" src="https://github.com/user-attachments/assets/2e16e645-4772-4e33-9bb8-0fc43ba97ba4" />

<img width="518" height="461" alt="image" src="https://github.com/user-attachments/assets/dd9f2228-26bc-44d0-ad2c-0e9c7423bfae" />

<img width="637" height="462" alt="image" src="https://github.com/user-attachments/assets/f034cfcc-da54-4c9e-b69e-1fe263d4190b" />

<img width="637" height="458" alt="image" src="https://github.com/user-attachments/assets/c42a7138-e081-43fb-b32e-91787d254f97" />


<img width="629" height="456" alt="image" src="https://github.com/user-attachments/assets/ead7b0bb-b2b2-4cb3-ae46-7736d4c863e1" />


<img width="529" height="442" alt="image" src="https://github.com/user-attachments/assets/f8ea09ae-ad41-4ae2-978a-d9bbf96ac3b7" />


<img width="487" height="451" alt="image" src="https://github.com/user-attachments/assets/46057543-1915-47c0-a8dd-300f576accc0" />


<img width="422" height="450" alt="image" src="https://github.com/user-attachments/assets/ae4f5ea3-56ac-43be-8d44-fd1c56dda845" />


<img width="423" height="217" alt="image" src="https://github.com/user-attachments/assets/267efa4b-dd9e-49fc-bdbf-6c5151ddb43d" />

## RESULT:
The analysis was performed successfully using Sleuth Kit, and the disk structure was understood in detail.
