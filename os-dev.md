Notes, problems, and exercises proposed by os-dev book.

# Chapter 2 - Computer Architecture and the Boot Process

The first program that is executed on the computer is the BIOS (Basic Input-Output System)
this program is stored in the CPU supplied by the Hardware manufacturer.
It provides us with basic ways to communicate with the hardware in place.

The BIOS also cycles along the boot sector of every storage device connected to the computer and transfers control of the computer to the boot sector once if finds the magic number (`0xaa55`) at the last two bytes of the first boot sector found.

The __Boot Sector__ is the first block of memory in a hard drive or media storage device.

The simplest boot sector we can write is one covered in 0 from address 0x0 to the 510 byte disk sector and write the magic number at the end of the boot sector.
```
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
***
00 00 00 00 00 00 00 00 00 00 00 00 00 00 55 aa
```
The magic BIOS number  was  earlier  described  as  the  16-bit  value `0xaa55` but  in  our  boot  sector  was written as the consecutive bytes `0x55` and `0xaa`.
This is because the `x86` architecture handles multi-byte values in `little-endian` format, whereby less significant bytes proceed more significant bytes, which is contrary to our familiar numbering system.

# Chapter 3 - Boot-sector Programming (In 16-bit real mode)

The program below is the simplest boot sector program we can create.
It tells the BIOS it is a valid boot sector (Last word of boot sector)
and stays on a infinite loop.

Remember the BIOS does not sequentially load the instructions of the first boot sector.
Rather, it jumps directly to the last Word, and checks if the `0xaa55` magic word is present.
If it is, it executes the code from the beginning of the boot sector.

```
;
; A simple  boot  sector  program  that  loops  forever.
;
loop:                     ; Define a label , "loop", that  will  allow
                          ; us to jump  back to it , forever.
  jmp  loop               ; Use a simple  CPU  instruction  that  jumps
                          ; to a new  memory  address  to  continue  execution.
                          ; In our case , jump to the  address  of the  current
                          ; instruction.
times  510-($-$$) db 0    ; When  compiled , our  program  must  fit  into  512 bytes ,
                          ; with  the  last  two  bytes  being  the  magic  number ,
                          ; so here , tell  our  assembly  compiler  to pad  out  our
                          ; program  with  enough  zero  bytes (db 0) to  bring  us to the
                          ; 510th  byte.
dw 0xaa55                 ; Last  two  bytes (one  word) form  the  magic  number 
                          ; so BIOS  knows  we are a boot  sector.
```

When the program above is compiled, `nasm boot_sect.asm -f bin -o boot_sect.bin` the binary file it generates will contain:

```
 eb fe 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
*
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 55 aa
```

Which contains the initial instructions (Infinite loop) at the begging and the magic Word at the end.

## Interrupts

In order to write to screen, we have to know about Interrupts.

Interrupts are a mechanism that allow the CPU temporarily to halt what it is doing and run  some  other,  higher-priority  instructions  before  returning  to  the  original  task.
An interrupt could be raised either by a software instruction (e.g.int 0x10 (Print to screen)) or by some hardware device that requires high-priority action (e.g. to read some incoming data from a network device).

Each interrupt is represented by a unique number that is an index to the interrupt vector, a table initially set up by BIOS at the start of memory (i.e.  at physical address 0x0) that contains address pointers to interrupt service routines(ISRs).
An ISR is simply a sequence of machine instructions,  much like our boot sector code,  that deals with a specific interrupt (e.g.  perhaps to read new data from a disk drive or from a network card)

## Print strings - question 4

Jumping foreword, we can create a simple boot sector program that prints strings.

The below file is in charge of printing the strings. 
It contains the functions needed for the task.

```
; Function to print a string

print_string:
  pusha              ; Push all the register values to the stack
print:
  mov al, [bx]       ; Move the contents of the BX register to the al, so we can print
  cmp al, 0          ; Compare to 0. If it's not 0, go to print again
  je end             ; If the value pointed by the bx register is 0, we have reached the end of the string
  mov ah, 0x0e       ; BIOS tele-type output
  int 0x10           ; Print the contents of the al register
  add bx, 1          ; Increase bx address pointer, this will go to the next character on the string
  jmp print          ; Next iteration!

end:
  jmp print_CR
  jmp print_new_line
  popa               ; pop all registers and return to original address.
  ret

print_new_line:
  mov al, 10         ; Print carriage return
  mov ah, 0x0e       ; BIOS tele-type output
  int 0x10           ; Print the contents of the al register
  ret

print_CR:
  mov al, 13         ; Print carriage return
  mov ah, 0x0e       ; BIOS tele-type output
  int 0x10           ; Print the contents of the al register
  ret

  
```

Now, we have to write the `main` program, the one that actually handles the functions and prints the code.

```
;
; A boot sector that prints a string using our function.
;
[org 0x7c00]    ; Tell the assembler where this code will be loaded

  mov bx, HELLO_MSG          ; Use BX as a parameter to our function, so
  call print_string          ; we can specify the address of a string.

  mov bx, GOODBYE_MSG
  call print_string

  jmp $                      ; Hang

%include "print_string.asm"  ; Loads the contents of the file and pastes it in this location

; Data
HELLO_MSG:
  db "Hello, World!", 0      ; The 0 at the end tells the routine when the stop printing characters

GOODBYE_MSG:
  db "Goodbye!", 0 

jmp $                        ; Padding  and  magic  number.
times  510-($-$$) db 0       ; Populate the rest of the sector with 0 until the 510 byte.
dw 0xaa55                    ; Write the magic word on the last Word of the sector
```
## Segmentation

in 16-bit real mode, processor can only access 16-bit registers.
The maximum size of the registers is 16 bits, which means that the highest address we can reference in an instruction is 0xffff. (64KB)
To access a wider range of memory locations, we use Registers.
Segment-based addressing allows us to reach further into memory, up to a little over 1 MB (0xffff * 16 + 0xffff)
There are several registers, each for a specific type of data. (Called segment registers)

* _cs_ : Code segment
* _ds_ : Data segment
* _ss_ : Stack segment
* _es_ : Extra segment

To calculate the real location of some data on disk, we have to multiply the segment base address * 16 (16-bit registers) and add the data value stored in the instruction.

if we set `ds` to `0x4d` and then issue the statement `mov ax, [0x20]`, the value stored in ax will actually be loaded from address `0x4d0` (16 * 0x4d + 0x20).

Just because we can store a literal address directly into a general purpose register (e.g. `mov ax, 0x1234` or `mov cx, 0xdf`), it doesn’t mean we can do the same with every type of register, such as segment registers; and so, we must take an additional step to transfer the value via a general purpose register.

Suppose  that  the programmer wanted to store the value of `ax` at the address `0x4fe56`.
Without segment-based addressing, the best the programmer could do is this: 

`mov [0xffff], ax` 

which falls way short of the intended address.
Whereby, using a segment register, the task could be achieved as follows: 

```
mov bx, 0x4000
mov es, bx
mov [es:0xfe56], ax
```

# Chapter 4 - Entering 32-bit Protected Mode

the global descriptor table(GDT) is a complex data structure in memory which defines memory segments and their protected-mode attributes.
It is programmed in assembly.
We don't have access to BIOS routines, as they are programmed to work in 16-bit real mode, not in 32-bit protected mode.
Therefore, a 32-bit OS has to provide it's own device drivers.

Print a string in 32-bit mode, without BIOS routines.

```
[bits 32]

; Define some constants
VIDEO_MEMORY equ 0xb8000
WHITE_ON_BLAVK equ 0x0f

; Prints a null-terminated string pointed to by EDX
print_string_pm:
  pusha
  mov edx, VIDEO_MEMORY   ; Set edx to the start of vid mem.

print_string_pm_loop:
  mov al, [ebx]           ; Store the char at EBX in AL
  mov ah, WHITE_ON_BLAVK  ; Store the attributes in AH

  cmp al, 0               ; If (al == 0), at end of string, so
  je print_string_pm_done ; Jump to done

  mov [edx], ax           ; Store char and attributes at current character cell.
                          ; The connected video device will read memory locations (Cells).
                          ; In one location it stores the ascii value of the character to 
                          ; print, and in the next location, it stores it's attributes
  
  add ebx, 1              ; Increment EBX to the next char in string
                          ; A string predefined earlier in the program
  add edx, 2              ; Move to next character cell in vic mem
                          ; Go to the next second address (ascii code + attributes)

  jmp print_string_pm_loop ; Loop around to print the next character

print_string_pm_done:
  popa
  ret                     ; Returns from the function
```
In 32-bit mode, a segment register becomes an index to a particular segment descriptor(SD) in the GDT.
A segment descriptor is an 8-byte structure that defines the following properties of a protected-mode segment:

* Base address (32 bits), which defines where the segment begins in physical memory
* Segment Limit (20 bits), which defines the size of the segment
* Various  flags,  which  affect  how  the  CPU  interprets  the  segment,  such  as  the privilege level of code that runs within it or whether it is read or write-only.

# 5. Writing, Building and Loading your Kernel

To transform C code to assembly code, we first have to compile and link it first.
The process of compilation generates a annotated pseudo-binary, which then has to be linked with other parts of the program to be created.

The commands:

* Compilation:
    * `gcc -ffreestanding -c <C_program_file.c> -o <Object_file.o>`
* Linking
    * `ld -o <Binary_file> -Ttext 0x0 --oformat binary <Object_file.o>`
