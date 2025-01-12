# Registers

- $0217: 2 Byte Address of R/W buffer
- $0219: 1 Byte Length of R/W buffer (max 256)
- $021A: 2 Byte Address of command buffer
- $021C: 1 Byte Length of command buffer (max 256)
- $021D: 1 Byte for return value (success = $FF, error = $00)
- $021E: 1 Byte for last error type
- $021F: 1 Byte for command flow

## Error types

| Binary | Hex | Meaning |
| --- | --- | --- |
| %11000001 | $C1 | "No such file or directory" |
| %10100001 | $A1 | "Not a directory" |
| %10010001 | $91 | "Is a directory" |
| %10001001 | $89 | "Missing parameter" |
| %10000101 | $85 | "Directory exists" |
| %10000011 | $83 | "File exists" |
| %11100001 | $E1 | "Directory not empty" |
| %10110001 | $B1 | "Not a file" |
| %10011001 | $99 | "Unknown command" |
| %10001101 | $8D | "Not a program" |

## Command Flow

| Binary | Hex | Meaning |
| --- | --- | --- |
| %11100001 | $E1 | Command ready for processing (Set by User) |
| %10011001 | $99 | Command processing in progress (Set by Storage) |
| %10000111 | $87 | Command processing done (Set by Storage) |

## Filesystem Object Types

| Binary | Hex | Meaning |
| --- | --- | --- |
| 11100001 | $E1 | Directory |
| 10011001 | $99 | File |
| 10000111 | $87 | Program |

Example output of 'ls' command:
```
>ls
 ID Type  Size Name
  0 DIR  ----- DirectoryWithMaximumLeng
  1 FIL  65535 Dump.txt
  2 FIL    128 Notes.txt
 10 PRG   3475 Snake
255 DIR  ----- 
```
## Restrictions

- max command buffer length 32
- max R/W buffer length 256
- max file size 64 KB
- max filename length 24 (Extensions not necessary) [necessary restriction? We could store longer names and ls could just show first part of name]
- max path length 256 - 3 (dir structure could be deeper but can't accessed directly)

## Storage Commands

| Command syntax | Meaning | Result |
| --- | --- | --- |
| "GTD(Index/Name/Path)" | gotoDirectory [INDEX/NAME/PATH] | boolean in result value |
| "FOC" | getFilesystemObjectsCount | count result value |
| "GFT(Index)" | getFilesystemObjectType [INDEX] | 1 byte type in R/W buffer |
| "GFN(Index)" | getFilesystemObjectName [INDEX] | X bytes name in R/W buffer |
| "GFS(Index)" | getFileSize [INDEX] | 2 bytes size in R/W buffer |
| "GWD" | getWorkingDir | X bytes path in R/W buffer |
| "CRF(Name/Path)" | createFile [NAME/PATH] | 1 byte index in R/W buffer |
| "CRD(Name/Path)" | createDirectory [NAME/PATH] | 1 byte index in R/W buffer |
| "RMF(Name/Path)" | removeFile [NAME/PATH] | boolean in result value |
| "RMD(Name/Path)" | removeDirectory [NAME/PATH] | boolean in result value |
| "SFC(Length,Name)" | saveFileContent [LENGTH, NAME] | 1 byte length and X bytes content in R/W buffer |
| "AFC(Length,Name)" | appendFileContent [LENGTH, NAME] | 1 byte length and X bytes content in R/W buffer |
| "RFC(Name)" | readFileContent [NAME] | 1 byte read status, 1 byte current length and X bytes content in R/W buffer |
| "*RFO(Offset,Name)" | readFileContentAtOffset [OFFSET,NAME] | X bytes content in R/W buffer |
| "*RFP(Name)" | resetFilePointer [NAME] | boolean in result value |
| "EFO(Name)" | existsFilesystemObject | boolean in result value |
| "ISF(Name)" | isFile | boolean in result value |
| "ISD(Name)" | isDirectory | boolean in result value |
| "ISP(Name)" | isProgram | boolean in result value |
| "GLA(Name)" | getLoadAddress | boolean in result value and 2 bytes load address in R/W buffer |

* not implemented yet

### readFileContent

- stores read pointer internally
- status byte:
  - $00 error
  - $80 not finished reading file
  - $FF finished reading file
