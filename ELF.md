# ELF 란 ?
소스코드 `hello.c`를 짜고 `gcc`를 통해 실행파일 `a.out`만 만들면 프로그램이 정상적으로 실행된다.  신기한건 분명히 `main()` 함수를 포함해서 겨우 몇줄안되는 코드만 작성했을뿐인데 CPU를 활용해서 모니터 디스플레이 화면에 흰색 픽셀로 "hello" 글씨를 그릴 수 있다.  바로 이 신기한 작업이 가능한건 OS와 컴파일러, 링커를 포함한 시스템프로그램들이 뒷받침해주고 있기 때문이고 그들이 `ABI(Application Binary Interface)`라는 여러가지 약속을 미리 해두었기때문이다.  함수호출규약(Calling convention), 시스템콜, 데이터의 size, alignment, type, 바이너리 파일형식등의 약속들이 있고 바이너리(실행)파일형식 약속 중 대표적인게 ELF 파일형식이다.  이런 약속이 없으면 당연히 링킹작업이나 실행파일 정상실행을 위해서 프로그래머가 직접 밑단(Low-Level) 작업을 따로 해줘야하는 상황이 벌어질 수 있다.  (물론 임베디드 환경처럼 독립적으로 OS도 없이 실행되는 Firmware 라면 이러한 ELF 파일형식 약속은 필요없을 수 있다.)

ELF란 `Executable and Linkable Format`의 줄임말로 바이너리파일을 **실행할때** 또는 **링킹할때** 필요한 하나의 파일형식 **약속** 이다.  다시 말해서 소스코드내에 직접구현하지 않았던 `printf()`와 같은 함수를 정상호출하기위해서 링커는 일정한 format(ELF)에 맞춰서 **링킹**할 수 있고, CPU나 LCD 모니터등과 같은 H/W를 신경쓰지않게 해주는 OS가 실행파일 `a.out`을 일정한 format(ELF)에 맞춰서 정상적으로 **실행**시킬 수 있다.  반복해서 말하지만 이런 약속이 없다면 프로그래머가 직접 링킹이나 실행을 위해 밑단(Low-Level) 작업을 따로 해줘야하는 상황이 벌어질수있다.

좀더 구체적으로 ELF라는 파일형식대로 **어떻게** 바이너리파일(실행파일)이 **링킹되고 만들어지는지** 또 **어떻게** ELF파일형식에 따라 잘 **실행** 될 수 있는지 알아보자.

# 실행파일(ELF 바이너리) 만들어지는 과정
소스코드부터 ELF에 맞춰서 바이너리가 어떻게 만들어지는지 과정부터 살펴보자.
우선 예제 소스인 `hello.c`를 확인해보면 아래와 같다.
```
$ file hello.c
hello.c: C source, ASCII text
```
```
$ cat hello.c
#include <stdio.h>

#define TEST 10

void bar()
{
	printf("bar\n");
}

void foo()
{
	printf("foo\n");
	bar();
}

void main()
{
	int a = TEST;
	printf("%d\n", a);
	printf("hello\n");
	foo();
}
```

## Step 1: Preprocessor (cpp)
 `#include` 나 `#define` 되어있는것들을 컴파일 전에 전처리 작업을 하여 `hello.i`를 만든다. ( `$ gcc -E hello.c` 명령으로도 전처리 작업을 수행해볼 수 있다.)
```
$ cpp [ other args ] -o hello.i hello.c
```
만들어진 `hello.i` 파일을 확인해보면 전처리 되긴했지만 동일하게 C 소스파일인것을 알 수 있다.
```
$ file hello.i
hello.i: C source, ASCII text
```
그리고 `hello.i`의 내용을 살펴보면 아래와 같이 hello.c에는 작성하지 않았던 여러가지 함수나 변수같은 선언들이 잔뜩 위에 덧붙혀진것을 확인 할 수 있다.
```
$ cat hello.i
# 1 "hello.c"
# 1 "<built-in>"

... (생략) ...

# 64 "/usr/include/stdio.h" 3 4
typedef struct _IO_FILE __FILE;

...

extern char *ctermid (char *__s) __attribute__ ((__nothrow__ , __leaf__));
# 912 "/usr/include/stdio.h" 3 4

...

void bar()
{
 printf("bar\n");
}

void foo()
{
 printf("foo\n");
 bar();
}

void main()
{
 int a = 10;
 printf("%d\n", a);
 printf("hello\n");
 foo();
}
```
## Step 2: Compiler (cc1)
C 컴파일러로 어셈블리 코드 (e.g. `hello.S`)를 생성한다.
(`$ gcc -S hello.i` 또는 `$ gcc -S hello.c` 명령으로도 동일한 작업을 수행할 수 있다.)
```
$ cc1 [ other args ] -o hello.S hello.i
```
생성된 `hello.S` 파일을 확인 해보면 어셈블리 소스코드인것을 확인해볼 수 있다.
```
$ file hello.S
hello.S: assembler source, ASCII text
```
`hello.S`의 내용을 살펴보면 아래와 같이 해당 머신(x86)에 맞춰서 생성된 instruction들을 확인해볼 수 있다.
```
$ cat hello.S

... (생략) ...

main:
.LFB2:
	.cfi_startproc
	pushq	%rbp
	.cfi_def_cfa_offset 16
	.cfi_offset 6, -16
	movq	%rsp, %rbp
	.cfi_def_cfa_register 6
	subq	$16, %rsp
	movl	$10, -4(%rbp)
	movl	-4(%rbp), %eax
	movl	%eax, %esi
	movl	$.LC2, %edi
	movl	$0, %eax
	call	printf
	movl	$.LC3, %edi
	call	puts
	movl	$0, %eax
	call	foo
	nop
	leave
	.cfi_def_cfa 7, 8
	ret
	.cfi_endproc
.LFE2:
	.size	main, .-main
	.ident	"GCC: (GNU) 7.0.1 20170405 (experimental)"
	.section	.note.GNU-stack,"",@progbits
```
## Step 3: Assembler (as)
(여기서 부터 본격적으로 'ELF'에 대한 이야기가 시작되는데) 어셈블러를 통해서 ELF파일 형식에 맞춰서 `hello.o` 오브젝트파일을 만든다. 어셈블코드내용을 하나하나 기계어로 맵핑시켜서 바이너리파일을 만드는과정이다.
```
$ as [ other args ] -o hello.o hello.S
```
아래와 같이 'ELF' 형식이라는것을 `file` 명령을 통해서 확인할 수 있다. 그리고 아직 실행 가능한 상태가 아니기 때문에 `relocatable`로 표시되어있는것도 확인해 볼 수 있다.
```
$ file hello.o
hello.o: ELF 64-bit LSB relocatable, x86-64, version 1 (SYSV), not stripped
```
이렇게 `hello.o` 오프젝트파일을 ELF 파일형식을 지켜서 만들어 두었기 때문에 차후에 **링킹 할때** 이전에 (동일하게 ELF형식으로) 만들어둔 (필요한)오프젝트파일들(crt1.o, crtbegin.o 등)과 링킹을 정상적으로 할 수가 있게 된다.

* 참고로 crt1.o 과 같은 오브젝트 파일은 "C runtime"을 의미하는데 `crt0`나 `crt1`의 숫자가 "the very beginning"을 의미한다. `ctr1.o`는 실행파일의 실제 시작주소(Entry point address)가 되는 `_start` 함수가 구현되어 있는데 아래와 같이 (`readelf`명령을 통해서) `crt1.o`의 symbal table에서 확인해볼 수 있고

```
$ readelf -s /usr/lib/x86_64-linux-gnu/crt1.o

Symbol table '.symtab' contains 16 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND
     1: 0000000000000000     0 SECTION LOCAL  DEFAULT    2
     2: 0000000000000000     0 SECTION LOCAL  DEFAULT    1
     3: 0000000000000000     0 SECTION LOCAL  DEFAULT    4
     4: 0000000000000000     0 SECTION LOCAL  DEFAULT    5
     5: 0000000000000000     0 SECTION LOCAL  DEFAULT    7
     6: 0000000000000000     0 SECTION LOCAL  DEFAULT    8
     7: 0000000000000000     0 SECTION LOCAL  DEFAULT    9
     8: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND __libc_csu_fini
     9: 0000000000000000    42 FUNC    GLOBAL DEFAULT    2 _start
    10: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND __libc_csu_init
    11: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND main
    12: 0000000000000000     0 NOTYPE  WEAK   DEFAULT    7 data_start
    13: 0000000000000000     4 OBJECT  GLOBAL DEFAULT    4 _IO_stdin_used
    14: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND __libc_start_main
    15: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT    7 __data_start
```
아직 실행파일(`hello`)가 만들어진것은 아니지만 실제로 링킹작업(결합과 재배치)까지 모두 마무리 된다면 Entry point address가 되는 `_start` 함수를 아래와같이 확인 해볼 수 있다. (이는 `Step 4` 작업이 끝난 후에 가능하다.)
```
$ readelf -a hello | grep 400420
  Entry point address:               0x400420
  [13] .text             PROGBITS         0000000000400420  00000420
    13: 0000000000400420     0 SECTION LOCAL  DEFAULT   13
    59: 0000000000400420    42 FUNC    GLOBAL DEFAULT   13 _start
```

## Step 4: Linker (ld)
이제 해당 `hello.o` 오브젝트파일과 추가적으로 필요한 파일들(ctr1.o, crtbegin.o 등)을 **결합**하고 **재배치** 하면 실행가능한 바이너리파일 `hello`가 생성 된다.
```
$ ld -o hello [ sys obj files and args ... ] hello.o
```
생성된 `hello` 실행파일을 확인해보면 `executable` 표시를 확인할 수 있다.
```
$ file hello
hello: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, not stripped
```

이제 `readelf`명령을 통해서 완성된 ELF 바이너리파일 `hello`를 열어보고 ELF형식은 어떤항목들이 있고 주요 항목들 위주로 각각 어떤의미를 가지는지 살펴보도록 하자.

# ELF 구조와 구성
ELF는 다음과 같은 구조로 구성되어있다.

| ELF header                 |
| :-------------------------:|
| Program header table       |
|                            |
|       Sections             |
|                            |
| Section header table       |

ELF의 구성에 있어서 가장 중요한건 'section'이다.
결국 ELF라는게 프로그램을 **실행(Execution)** 하거나 **링킹(Linking)**할때 필요한 내용들을 **여러가지 목적**에 따라서 '**section**'단위로 나눠서 파일로 저장하는겠다는것이기 때문이다.

위의 예제로 본다면 `hello`라는 ELF 바이너리는 각 목적에 따른 28개의 'section'으로 구성된다.  변수와 함수들을 담아두기 위한 section(`.symtab`), (내가짠 코드가 컴파일되서 나온) instruction들을 모아둔 section(`.text`), 초기화안되서 프로그램 시작할때 0으로 초기화할 section(`.bss`) 등이 있다.  유사한 'section'을 묶어놓은것을 '**segment**'라고 하고 `Program header table`은 각 segment에 대한 meta data(type, offset, virtual address 등)들을 가지고 있다.

## Segments 와 Program header table
프로그램을 **실행(Execution)**할때는 일일이 'section'단위로 로드시키지않고 '**segment**'단위로 로드시킨다.  다시말하면 로더가 프로그램을 실행할때 (각 segment의 정보가 담긴)`Program header table`을 참고해서 어떤 'segment'를 얼마나 읽어들여서 메모리에 로드시킬지를 결정한다.

예를 들어 아래와 같이 `Program headers` (i.e. 각 segment의 정보들)을 확인해보면 아래와 같다.  기본적으로 `Program Headers:`와 `Section to Segment mapping:`로 나뉘게 되는데 둘다 똑같이 각 'segment'의 정보들을 나타낸다. 다만 차이점은 `Program Headers:`에서는 각 segment의 이름, 옵셋, 가상주소등의 정보들을 보여주는것이고 `Section to Segment mapping:`은 순서(index)에 따라서 각 segment가 포함하는 'section'들의 내용을 보여주는 차이가 있다.
```
$ readelf -l hello

Elf file type is EXEC (Executable file)
Entry point 0x400420
There are 8 program headers, starting at offset 64

Program Headers:
  Type           Offset             VirtAddr           PhysAddr
                 FileSiz            MemSiz              Flags  Align
  PHDR           0x0000000000000040 0x0000000000400040 0x0000000000400040
                 0x00000000000001c0 0x00000000000001c0  R E    8
  INTERP         0x0000000000000200 0x0000000000400200 0x0000000000400200
                 0x000000000000001c 0x000000000000001c  R      1
      [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
  LOAD           0x0000000000000000 0x0000000000400000 0x0000000000400000
                 0x0000000000000774 0x0000000000000774  R E    200000
  LOAD           0x0000000000000778 0x0000000000600778 0x0000000000600778
                 0x0000000000000228 0x0000000000000230  RW     200000
  DYNAMIC        0x0000000000000788 0x0000000000600788 0x0000000000600788
                 0x00000000000001d0 0x00000000000001d0  RW     8
  NOTE           0x000000000000021c 0x000000000040021c 0x000000000040021c
                 0x0000000000000020 0x0000000000000020  R      4
  GNU_EH_FRAME   0x00000000000005f8 0x00000000004005f8 0x00000000004005f8
                 0x0000000000000044 0x0000000000000044  R      4
  GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000000 0x0000000000000000  RW     10

 Section to Segment mapping:
  Segment Sections...
   00     
   01     .interp
   02     .interp .note.ABI-tag .hash .dynsym .dynstr .gnu.version .gnu.version_r .rela.dyn .rela.plt .init .plt .plt.got .text .fini .rodata .eh_frame_hdr .eh_frame
   03     .init_array .fini_array .dynamic .got .got.plt .data .bss
   04     .dynamic
   05     .note.ABI-tag
   06     .eh_frame_hdr
   07
```

## Sections
위에서 언급한 바와같이 `hello`라는 ELF바이너리를 예시로 볼때 다양한 목적에 따라서 28개의 section으로 나뉘어져 있다. 아래와 같이 section단위로 ELF 구성내용을 살펴볼 수 있다.
```
$ readelf -S hello
There are 29 section headers, starting at offset 0x12e0:

Section Headers:
  [Nr] Name              Type             Address           Offset
       Size              EntSize          Flags  Link  Info  Align
  [ 0]                   NULL             0000readelf -S hello
There are 29 section headers, starting at offset 0x12e0:

Section Headers:
  [Nr] Name              Type             Address           Offset
       Size              EntSize          Flags  Link  Info  Align
  [ 0]                   NULL             0000000000000000  00000000
       0000000000000000  0000000000000000           0     0     0
  [ 1] .interp           PROGBITS         0000000000400200  00000200
       000000000000001c  0000000000000000   A       0     0     1
  [ 2] .note.ABI-tag     NOTE             000000000040021c  0000021c
       0000000000000020  0000000000000000   A       0     0     4
  [ 3] .hash             HASH             0000000000400240  00000240
       0000000000000028  0000000000000004   A       4     0     8
  [ 4] .dynsym           DYNSYM           0000000000400268  00000268
       0000000000000078  0000000000000018   A       5     1     8
  [ 5] .dynstr           STRTAB           00000000004002e0  000002e0
       0000000000000044  0000000000000000   A       0     0     1
  [ 6] .gnu.version      VERSYM           0000000000400324  00000324
       000000000000000a  0000000000000002   A       4     0     2
  [ 7] .gnu.version_r    VERNEED          0000000000400330  00000330
       0000000000000020  0000000000000000   A       5     1     8
  [ 8] .rela.dyn         RELA             0000000000400350  00000350
       0000000000000018  0000000000000018   A       4     0     8
  [ 9] .rela.plt         RELA             0000000000400368  00000368
       0000000000000048  0000000000000018  AI       4    22     8
  [10] .init             PROGBITS         00000000004003b0  000003b0
       000000000000001a  0000000000000000  AX       0     0     4
  [11] .plt              PROGBITS         00000000004003d0  000003d0
       0000000000000040  0000000000000010  AX       0     0     16
  [12] .plt.got          PROGBITS         0000000000400410  00000410
       0000000000000008  0000000000000000  AX       0     0     8
  [13] .text             PROGBITS         0000000000400420  00000420
       00000000000001b2  0000000000000000  AX       0     0     16
  [14] .fini             PROGBITS         00000000004005d4  000005d4
       0000000000000009  0000000000000000  AX       0     0     4
  [15] .rodata           PROGBITS         00000000004005e0  000005e0
       0000000000000016  0000000000000000   A       0     0     4
  [16] .eh_frame_hdr     PROGBITS         00000000004005f8  000005f8
       0000000000000044  0000000000000000   A       0     0     4
  [17] .eh_frame         PROGBITS         0000000000400640  00000640
       0000000000000134  0000000000000000   A       0     0     8
  [18] .init_array       INIT_ARRAY       0000000000600778  00000778
       0000000000000008  0000000000000000  WA       0     0     8
  [19] .fini_array       FINI_ARRAY       0000000000600780  00000780
       0000000000000008  0000000000000000  WA       0     0     8
  [20] .dynamic          DYNAMIC          0000000000600788  00000788
       00000000000001d0  0000000000000010  WA       5     0     8
  [21] .got              PROGBITS         0000000000600958  00000958
       0000000000000008  0000000000000008  WA       0     0     8
  [22] .got.plt          PROGBITS         0000000000600960  00000960
       0000000000000030  0000000000000008  WA       0     0     8
  [23] .data             PROGBITS         0000000000600990  00000990
       0000000000000010  0000000000000000  WA       0     0     8
  [24] .bss              NOBITS           00000000006009a0  000009a0
       0000000000000008  0000000000000000  WA       0     0     1
  [25] .comment          PROGBITS         0000000000000000  000009a0
       0000000000000029  0000000000000001  MS       0     0     1
  [26] .shstrtab         STRTAB           0000000000000000  000011eb
       00000000000000f0  0000000000000000           0     0     1
  [27] .symtab           SYMTAB           0000000000000000  000009d0
       0000000000000618  0000000000000018          28    43     8
  [28] .strtab           STRTAB           0000000000000000  00000fe8
       0000000000000203  0000000000000000           0     0     1
Key to Flags:
  W (write), A (alloc), X (execute), M (merge), S (strings), l (large)
  I (info), L (link order), G (group), T (TLS), E (exclude), x (unknown)
  O (extra OS processing required) o (OS specific), p (processor specific)
```
계속해서 각 section에 대한 구체적인 내용과 목적에 대해서 알아보자.

##




## 참고
- http://www.skyfree.org/linux/references/ELF_Format.pdf
- 유닉스 리눅스 프로그래밍 필수 유틸리티 (저자 백창우)
- http://www2.cs.uidaho.edu/~krings/CS270/Notes.S10/270-F10-03.pdf
- http://bbolmin.tistory.com/33
- https://bpsecblog.wordpress.com/2016/03/07/about_got_plt_1/
- https://en.wikipedia.org/wiki/Crt0
- https://en.wikipedia.org/wiki/Application_binary_interface
