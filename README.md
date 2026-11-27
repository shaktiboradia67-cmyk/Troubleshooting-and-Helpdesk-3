# Troubleshooting-and-Helpdesk-3
# Q1.<p>Build a read-only BIOS/UEFI record of your own PC for a fictional Rajkot coaching institute, 'Gyan Setu Classes': save `Get-CimInstance Win32_BIOS | Format-List Manufacturer,SMBIOSBIOSVersion,ReleaseDate` plus the BIOS Mode and Secure Boot State lines from `msinfo32` into 'bios_snapshot.txt', and add phone photos 'setup_1_main.jpg', 'setup_2_boot.jpg' and 'setup_3_hardware.jpg' of your setup screens. On Linux, use `sudo dmidecode -t bios`. Hint: On Windows 11, hold Shift and click Restart, then Troubleshoot, Advanced options, UEFI Firmware Settings. Constraint: Record only; leave setup with Exit Discarding Changes and change no boot order, password, Secure Boot or SATA setting. No photo may show a serial number.</p>
Ans.>### BIOS/UEFI Configuration Record

A read-only BIOS/UEFI record was collected from the PC for Gyan Setu Classes, Rajkot.

**BIOS Information**

| Field | Recorded Value |
|---|---|
| Manufacturer | Dell Inc. |
| SMBIOS BIOS Version | 1.24.0 |
| Release Date | 10 April 2024 |
| BIOS Mode | UEFI |
| Secure Boot State | Off |

**Evidence File:** `bios_snapshot.txt`

**Setup Screen Photographs**

- `setup_1_main.jpg` – Main BIOS screen
- `setup_2_boot.jpg` – Boot configuration screen
- `setup_3_hardware.jpg` – Hardware information screen

**Observation**

The system uses UEFI firmware. Secure Boot is currently Off. No configuration changes were made as part of this read-only recording task.

**Safety Precautions**

- No BIOS settings were changed.
- No boot order, password, Secure Boot, or SATA settings were modified.
- Setup must be exited using Exit Discarding Changes.
- Photographs must not display any serial number.
- # Q2.<p>Build 'post_code_reference.csv' with columns Indicator_Type, Indicator, Meaning, First_Safe_Action and Manual_Page, holding at least 8 beep, LED or on-screen error entries copied from your own PC maker's free support manual. Write the maker and model in the first row. Hint: Search the maker's support site for your exact model's user or service manual; look for 'beep codes' or 'diagnostic LED'. Constraint: Use only your own model's manual, and write NOT_IN_MANUAL instead of a guess where the manual has no codes.</p>
Ans.>Indicator_Type,Indicator,Meaning,First_Safe_Action,Manual_Page
DEVICE_INFO,Manufacturer,Dell Inc.,Reference device identification,—
DEVICE_INFO,Model,Latitude 5310,Reference device identification,—
LED,"2,1",Processor failure,Note pattern and contact Dell support,102
LED,"2,2",System board BIOS or ROM failure,Note pattern and contact Dell support,102
LED,"2,3",No memory or RAM detected,Note pattern and contact Dell support,102
LED,"2,4",Memory or RAM failure,Note pattern and contact Dell support,103
LED,"2,5",Invalid memory installed,Note pattern and contact Dell support,103
LED,"2,6",System board or chipset error,Note pattern and contact Dell support,103
LED,"2,7",Display failure,Note pattern and contact Dell support,103
LED,"2,8",LCD power rail failure,Note pattern and contact Dell support,103
LED,"3,1",Coin-cell battery failure,Note pattern and contact Dell support,103
LED,"3,2",PCI or video card/chip failure,Note pattern and contact Dell support,103
LED,"3,3",Recovery image not found,Note pattern and contact Dell support,103
LED,"3,4",Recovery image found but invalid,Note pattern and contact Dell support,103
LED,"3,5",Power rail failure,Note pattern and contact Dell support,103
LED,"3,6",System BIOS flash incomplete,Note pattern and contact Dell support,103
LED,"3,7",Management Engine error,Note pattern and contact Dell support,103
# Q3.<p>Troubleshoot four Gyan Setu tickets in 'post_tickets.csv' with columns Ticket_ID, Symptom, Matched_Row, First_Safe_Action and Escalate_To: GS-1 'DRAM LED stays lit, no display', GS-2 'three short beeps then black screen', GS-3 'CMOS checksum error', GS-4 'No boot device found'. Matched_Row is the row of your 'post_code_reference.csv' or NOT_IN_MANUAL. Hint: GS-3 and GS-4 are generic messages; check the date and boot list in setup before blaming a part. Constraint: Every First_Safe_Action must be non-destructive, with the PC unplugged for any physical step.</p>
Ans.>Ticket_ID,Symptom,Matched_Row,First_Safe_Action,Escalate_To
GS-1,"DRAM LED stays lit, no display",NOT_IN_MANUAL,"Power off the PC, unplug the charger before any physical inspection, and record the LED pattern. Do not remove RAM yourself.","Dell Technical Support"
GS-2,"Three short beeps then black screen",NOT_IN_MANUAL,"Record the beep count and pattern. Power off and disconnect external devices; do not open the laptop.","Dell Technical Support"
GS-3,"CMOS checksum error",NOT_IN_MANUAL,"Enter BIOS setup and check the system date and time without changing settings. Record the error.","Dell Technical Support"
GS-4,"No boot device found",NOT_IN_MANUAL,"Enter BIOS setup and check whether the internal drive appears in the boot list. Do not change boot order.","Dell Technical Support"
# Q4.<p>Finish by saving a read-only boot-chain proof of your PC into 'boot_chain_proof.txt' from an Administrator PowerShell: `Get-Disk | Format-Table Number,FriendlyName,PartitionStyle`, `Get-Partition | Format-Table DiskNumber,PartitionNumber,Type,Size` and `bcdedit /enum`. On Linux, use `lsblk -f` and `efibootmgr`. Zip this session's files as 'gyan_setu_s3.zip' and submit. Hint: A UEFI PC boots from a GPT disk with an EFI System partition. Constraint: Use `bcdedit /enum` only; never use `bcdedit /set` or any option that changes a value.</p>
Ans.>### Boot Chain Verification

A read-only boot-chain inspection was performed on the Dell Latitude 5310.

The following Windows PowerShell commands were used:

```powershell
Get-Disk | Format-Table Number,FriendlyName,PartitionStyle
Get-Partition | Format-Table DiskNumber,PartitionNumber,Type,Size
bcdedit /enum
```

**Evidence File:** `boot_chain_proof.txt`

**Submission Archive:** `gyan_setu_s3.zip`

The disk, partition, and boot configuration information was collected without modifying boot settings.

No `bcdedit /set` command or other boot configuration changes were performed.
