# Introduction

**Project 01** 에서는 **xv6** Operating Systems 에서 **system call**에 대해 더 자세히 이해하기 위해, 부모 프로세스(parent process)의 부모 프로세스인 조부모 프로세스(grand-parent process)를 출력하는 `getgpid()` 시스템 콜을 구현하는 것을 목표로 합니다. 

해당 `getgpid()` 시스템 콜은 유저 프로그램에서 사용될 수 있어야 합니다.   

우리가 구현한 시스템 콜을 유저 프로그램에서 동작하는 것을 확인하기 위해 구현할 유저 프로그램의 이름은 **"project01"** 이며, 유저 프로그램은 과제를 수행한 사람의 학번, 프로세스의 id(pid), 조부모 프로세스의 id(gpid)를 출력합니다. 

아래는, 유저 프로그램 **"project01"** 을 실행한 예시 결과입니다.

```
Booting from Hard Disk..xv6...
cpu0: starting 0
sb: size 1000 nblocks 941 ninodes 200 nlog 30 logstart 2 inodestart 32 bmap start 58
init: starting sh
$ project01
My student id is 2022123123
My pid is 3
My gpid is 1
$
```

Wiki의 목차에 대해 간단히 설명하고 넘어가도록 하겠습니다.

**Design** 파트에서는 이번 프로젝트에서 유저 프로그램을 구현하기 위해 앞에서 설명했던 조건에 대해 어떻게 해당 `getgpid()` 시스템 콜을 구현할 것이고, 이 시스템 콜을 어떻게 유저 프로그램에서 사용할 수 있을지에 대해 자세히 설명하며 세부적인 구현 계획에 대해 설명하도록 하겠습니다.

**Implement** 파트에서는 Design 파트에서 설명한 구현 계획을 바탕으로 `getgpid()` 함수를 어떻게 구현하였는지에 대한 전체적인 설명과, 어떻게 해당 시스템 콜을 등록하고 유저 프로그램에서 사용하였는지에 대해 설명할 것입니다.

**Result** 파트에서는 `getgpid()`를 호출하는 `project01` 유저 프로그램의 컴파일 및 실행 결과에 대해 설명하고 유저 프로그램이 출력하는 결과들에 대해 분석해볼 것입니다.

**Trouble Shooting** 파트에서는 이번 프로젝트의 목표에 따라 `getgpid()` 시스템 콜과 유저 프로그램을 구현하는 과정에서 생겼던 문제나 의문점에 대해 설명하고, 이를 어떻게 해결하였는지 설명할 것입니다.

그럼 Design 파트로 가기 전에 먼저 우리가 구현할 `getgpid()`와 같은 **시스템 콜이 무엇인지**와 이 시스템 콜과 유저 프로그램이 동작할 **xv6에 대해** 간략히 설명하고 Design 파트로 이어가도록 하겠습니다.

## xv6란 무엇일까 ?

xv6를 설명하기 전에 먼저 컴퓨터를 사용하는 대부분의 사람이 들어본 **OS(Operating System)**, 우리 말로는 **운영체제**에 대해 간단히 알아보겠습니다.

운영체제가 없다면 우리는 바로 앞에 컴퓨터가 놓여있어도 우리가 원하는 아무런 명령도 내릴 수 없고, 수행도 할 수 없을 것입니다.

왜냐하면, 컴퓨터의 구성 요소인 수많은 하드웨어들은 0과 1이라는 수많은 전기 신호로 동작하는데 우리가 직접 각각의 하드웨어에 전기적 신호를 주면서 원하는 수행을 명령하거나 제어할 수도 없고 , 이러한 수많은 하드웨어들을 직접 관리하는 것이 현실적으로 불가능하기 때문입니다.

여기서 이러한 문제를 해결해주는 운영체제(Operating Systems) 는 사용자를 대신하여 컴퓨터의 하드웨어와 각 시스템 리소스들을 제어하고 관리하며 사용자의 명령을 전달해주는 역할을 통해, 사용자가 컴퓨터를 쉽고 안전하게 사용할 수 있도록 도와주는 소프트웨어라고 이해할 수 있습니다.

운영체제에는 우리가 평소에 익히 알고 있는 _Windows_ 운영체제, _macOS_ 운영체제 뿐만 아니라 _유닉스(Unix)_, _리눅스(Linux)_ 등 수많은 운영체제가 존재합니다.

xv6도 앞에서 설명한 이러한 운영체제 중 하나이고 특히 유닉스 운영체제와 기능적으로 비슷하고 일부 호환되는 **유닉스 계열** 운영체제입니다.

xv6는 더 자세히 말하자면 실제로 Windows나 macOS 처럼 대중들에게 널리 사용하기 위해 만들어진 운영체제가 아니라 MIT PDOS lab에서 운영체제 엔지니어링 코스의 교육 목적으로 만들어진 오픈 소스입니다.

교육 목적으로 만들어진 운영체제인 만큼, 간단하지만 os의 기본 동작 원리가 최소한으로 구현되어 있어서 배우는 입장에서 사용하기 편하고, [텍스트북](https://pdos.csail.mit.edu/6.S081/2020/xv6/book-riscv-rev1.pdf)이 존재하기 때문에 더 효과적으로 운영체제에 대해 이해할 수 있습니다.

따라서, 우리는 이렇게 최소한의 운영체제 기본 동작이 구현되어 있는 xv6에서 앞으로 project를 통해 운영체제에게 필요한 다양한 기능을 추가적으로 구현해보며 운영체제에 대한 이해를 넓힐 것입니다.

이번 프로젝트에서는 앞에서 설명한 시스템 콜을 직접 구현해보고 이를 사용하며 운영체제에서 시스템 콜이 어떻게 등록되고 사용되는지 알아보겠습니다.

## System Call이란 무엇일까 ?

이번 프로젝트의 목표는 **시스템 콜(System Call)** 을 구현하고 이를 유저 프로그램에서 사용하는 것입니다. 그렇다면 이 **시스템 콜**이라는 것은 무엇일까요 ?

시스템 콜을 설명하기 위해 하나의 예시를 들어보겠습니다.

우리가 워드 파일이나 한글 파일의 작성을 마치고 저장하려고 하면, SSD나 HDD와 같은 하드웨어 기억 장치에 해당 파일을 기록하여 저장해야 합니다.

하지만, 사용자가 아무 규칙이나 약속 없이 임의로 워드 파일이나 한글 파일과 같은 파일을 하드웨어 기억 장치에 저장하려고 한다면 이는 시스템과 하드웨어 입장에서 위험할 수 있는 일입니다.

만약 기억 장치의 잘못된 위치에 파일을 저장한다면, 원래 저장되어 있던 데이터를 손상시킬 수 있습니다. 

사용자가 잘못 저장한 위치가 중요한 정보를 담고 있던 파일이 저장되있는 위치이거나 운영체제의 중요한 코드가 적혀있던 위치였다면 심각한 경우 정말 중요한 데이터가 변조되어 복구 할 수 없게 되거나 운영체제 시스템 자체가 변조되어 다운되는 일이 생길 수도 있습니다.

따라서, 이러한 일을 방지하고자 운영체제는 **시스템 콜**이라는 것을 만들어, **사용자가 시스템 콜을 호출해야만** 운영체제의 **커널(Kernel, 운영 체제에서 시스템을 제어하는 핵심 소프트웨어)** 코드 영역으로 이동하여 **사용자 대신** 안전하게 하드웨어에 접근하여 파일을 쓰고 읽어오는 일을 수행해줍니다.

정리하자면, 사용자가 안전하게 운영체제의 시스템이나 하드웨어에 접근할 수 있도록 운영체제가 제공하는 여러 **서비스**들에 접근 할 수 있는 **인터페이스(Interface)** 입니다. 

아래 이미지는 위에서 예시를 들었던 파일 저장(I/O operations)처럼 운영체제가 제공하는 서비스들을 보여주는 이미지이며, 이미지에서 보듯이 사용자는 **user interfaces**에서 시스템 콜을 호출하여야만 운영체제가 제공하는 서비스들에 접근할 수 있습니다.

![image](https://github.com/juhyeongkim527/ELE3021/assets/138116436/cb4d4808-b18b-4caa-aafe-a8911734815c)

운영 체제는 파일 저장과 같은 I/O operations 뿐만 아니라 프로그램 실행(program execution), 자원 할당(resource allocation), 에러 탐지(error detection)과 같은 여러 서비스를 제공하며 이들 모두 커널에 정의된 시스템 콜을 이용해 접근할 수 있습니다.

그리고 운영체제는 여기서 **User Mode**와 **Kernel Mode**로 Mode를 나누어 시스템 콜을 호출했을 시에만 **Kernel Mode**로 이동하여 하드웨어에 접근할 수 있는 권한을 가지게 해줍니다.

따라서, 시스템 콜을 호출하지 않았을 시에는 사용자는 **User Mode**에 위치하기 때문에 하드웨어나 시스템에 대한 권한 자체가 존재하지 않게 되어 하드웨어나 시스템에 접근할 수 없는 것이며, 시스템 콜을 호출해야만 **Kernel Mode**로 바뀌어 하드웨어나 시스템에 접근할 수 있는 권한을 가지게 되는 것이죠.

아래는 **user interface**에서 시스템 콜을 호출했을 때 **User Mode**에서 **Kernel Mode**로 이동하는 흐름을 나타낸 이미지입니다.

<img width="1162" alt="image" src="https://github.com/juhyeongkim527/ELE3021/assets/138116436/c12164b9-c227-4125-8b2b-2c7ddeef78ef">

이제 xv6와 시스템 콜에 대해 대략적으로 이해했으니, 이번 프로젝트에서 구현할 시스템 콜인 `getgpid()`를 어떻게 구현하고 사용할지에 대한 계획을 Design 파트에서 살펴보겠습니다.

# Design

이번 프로젝트에서 구현할 시스템 콜인 `getgpid()`는 부모 프로세스의 부모 프로세스인 조부모 프로세스의 process id(pid)를 출력하는 시스템 콜입니다. 

먼저 이 시스템 콜을 구현하고 사용하기 위해서는 **"process"** 와 **"process id"** 는 무엇인지 알아야 합니다.

### Process란 무엇일까 ?

프로세스(process)는 프로그램 실행을 위한 정보를 담고 있는 자료 구조(Data Structure)입니다.

모든 프로세스는 실행되기 위해서 메모리에 올라가야 하고 메모리에 저장된 프로세스의 **Address Space**는 아래 4가지 영역으로 구분됩니다.

- 프로그램이 실행되기 위한 **program code**를 저장하는 **text section**
- 컴파일 시점에서 결정되는 **global 변수**나 **static 변수**가 저장되는 **data section**
- 컴파일 시점에서는 정해지지 않는 **function call(parameter, return address, local variables 등을 저장)** 이나 **context switch(PC와 stack pointer와 같은 레지스터 값을 저장)** 에서 사용되는 데이터를 저장하는 **Stack**
- c언어의 `malloc()` 함수처럼 **dynamic allocation**에서 사용되는 데이터가 저장되는 **Heap**

이미지로 표현하면 아래와 같습니다.

<img width="324" alt="image" src="https://github.com/juhyeongkim527/ELE3021/assets/138116436/23452e2f-5179-4234-981a-6da22e1e221f">

그리고 위와 같은 Address Space 뿐만 아니라 Process의 실행에 필요한 정보들을 담고 있는 data structure를 **PCB(Process Control Block)** 라고 하며 PCB에는 아래와 같은 정보가 저장됩니다.

- Process state
- Program counter
- CPU registers
- CPU scheduling information
- Memory-management information
- Accounting Information
- I/O status information

그럼 프로세스에 대해서는 이제 대략적으로 이해가 됬을 것입니다.

그럼 **process id(pid)** 는 무엇이고 왜 필요한 것일까요 ?

위 질문은 프로세스가 어떻게 생성되는지 알아보면서 이해할 수 있습니다.

모든 프로세스는 또 다른 프로세스에 의해 생성되고, 프로세스의 생성은 앞에서 설명했던 대표적인 시스템 콜 중 하나인 `fork()` 콜에 의해 이루어집니다.

그래서 `fork()` 시스템 콜을 통해 프로세스를 생성한 주체가 되는 프로세스를 **부모 프로세스(parent process)**라고 하고, 부모 프로세스에서 생성된 프로세스를 **자식 프로세스(child process)**라고 합니다.

그런데, 여기서 생성된 자식 프로세스는 부모 프로세스의 **모든 정보(resource)**를 완전히 복제하여 생성되기 때문에 `fork()` 콜로 생성 직후 둘을 구분할 수 없습니다.

하지만, 대부분 새로 생성한 프로세스의 생성 목적이나 수행 목표는 부모 프로세스와 다르기 때문에 우리는 부모 프로세스와 자식 프로세스를 구분하고 서로 다르게 관리해야 합니다.

이를 위해 **process identifier(pid)** 라는 것을 만들어 우리는 `fork()` 콜 직후 완전히 같은 부모 프로세스와 자식 프로세스를 구분할 수 있습니다. 

`fork()`콜은 내부적으로 pid를 return 하는데, 자식 프로세스는 `0`을 return 받고, 부모 프로세스는 **자식 프로세스의 pid**를 return 받기 때문에 여기서 두 프로세스는 구분되게 됩니다.

아래는 `fork()`콜을 통해 자식 프로세스를 생성하는 예시 코드입니다.

<img width="835" alt="image" src="https://github.com/juhyeongkim527/ELE3021/assets/138116436/01ce8592-4d42-4d7a-9c88-06b51782cbf0">

위의 코드에서 `else if (pid == 0)`인 조건은 child process를 뜻하는 조건이기 때문에, 여기서 child process가 `execlp("/bin/ls", "ls", NULL);` 코드를 수행하게 되면 이제 부모 프로세스와 내용이 달라져 서로 분기하게 되는 것입니다.

위의 설명을 통해 **프로세스가 무엇인지와 pid가 무엇인지** 이해할 수 있었을 것입니다.

그럼 우리가 구현할 `getgpid()` 시스템 콜을 어떻게 구현해야 할지에 대해서도 계획해 볼 수 있습니다.

먼저 조부모 프로세스의 pid를 알기 위해서는 현재 수행중인 프로세스의 pid와 부모 프로세스의 pid부터 알아야 할 것입니다. 

부모 프로세스의 pid를 알 수 있다면, 해당 pid를 통해 한번 더 부모 프로세스의 pid를 알아내서 조부모 프로세스의 pid를 알아낼 수 있을 것이니까요.

하지만, xv6에 구현되어 있는 시스템 콜이나 process의 정보를 담는 구조체(struct)를 알지 못하는 상태에서 pid를 알아내는 것은 매우 막막하게 느껴집니다.

따라서, 리눅스 쉘의 명령어 중 디렉토리를 이동하는 `cd <directory name>` 명령어를 통해 첫번째 lab에서 install한 xv6가 위치하는 directory인 `xv6-public`로 이동해서 현재 디렉토리의 파일 list를 보여주는 `ls` 명령어를 입력해보겠습니다. (실습 환경은 리눅스 배포판 중 하나인 Ubuntu 20.04 버전이므로 해당 쉘 명령어를 입력할 수 있습니다.)

아래는 `xv6-public` 디렉토리로 이동한 후 `ls` 명령어를 입력한 결과입니다.

<img width="744" alt="image" src="https://github.com/juhyeongkim527/ELE3021/assets/138116436/925a0334-162d-43a2-a26b-c744fc4ee9d9">

위 결과를 살펴보면 뭔가 **process**와 관련된 코드와 데이터가 저장된 파일일 것이라고 예상되는 `proc.c`, `proc.h` 파일이 존재하고, **system call**과 관련된 코드와 데이터가 저장된 파일일 것이라고 예상되는 `syscall.c`, `syscall.h`, `sysfile.c`, `sysproc.c` 파일이 존재합니다.

이제 이 파일에서 우리가 구현할 `getgpid()` 시스템 콜에 도움을 줄 수 있는 함수나 필요한 데이터가 있는지 하나씩 살펴보겠습니다.

## `proc.c`

먼저, `proc.c` 파일을 보면 process에 관한 여러 함수가 존재합니다. 특히 그 중 아래와 같이 우리가 위에서 프로세스와 함께 설명했던 `fork()` 시스템 콜을 구현하는데 필요한 `int fork(void){...}` 함수가 존재합니다. 
```
int
fork(void)
{
  int i, pid;
  struct proc *np;
  struct proc *curproc = myproc();

  // Allocate process.
  if((np = allocproc()) == 0){
    return -1;
  }

  // Copy process state from proc.
  if((np->pgdir = copyuvm(curproc->pgdir, curproc->sz)) == 0){
    kfree(np->kstack);
    np->kstack = 0;
    np->state = UNUSED;
    return -1;
  }
  np->sz = curproc->sz;
  np->parent = curproc;
  *np->tf = *curproc->tf;

  // Clear %eax so that fork returns 0 in the child.
  np->tf->eax = 0;

  for(i = 0; i < NOFILE; i++)
    if(curproc->ofile[i])
      np->ofile[i] = filedup(curproc->ofile[i]);
  np->cwd = idup(curproc->cwd);

  safestrcpy(np->name, curproc->name, sizeof(curproc->name));

  pid = np->pid;

  acquire(&ptable.lock);

  np->state = RUNNABLE;

  release(&ptable.lock);

  return pid;
}
```

해당 함수를 보면 우리가 위에서 설명했듯이 `pid`를 return 하는 구조를 가지고 있습니다. 여기서 제가 주목한 코드는 `struct proc *curproc = myproc();` 입니다.

해당 코드에서 알 수 있는 정보는 process의 정보를 담고 있을 것이라고 예상되는 `sturct proc`라는 구조체가 존재하며, 이 구조체를 가리키는 포인터 변수(`struct proc *curproc`)를  `myproc()` 함수로 return 받는 것을 보아 `myproc()` 함수는 현재 수행중인 프로세스의 정보를 담고 있는 `struct proc` 구조체의 포인터를 return 하는 것으로 추측해볼 수 있습니다.

예상하기에 `struct` 변수는 많은 c언어 소스 코드에서 헤더 파일에 위치하는 경우가 많을 것이기에 `proc.h` 파일에 존재할 것이라고 예상해볼 수 있고, `myproc()` 함수가 `proc.c` 소스 코드 내부에 있는지 한번 확인해보니 아래와 같이 `myproc()` 함수가 해당 소스 코드 내부에 존재함을 확인할 수 있습니다.

```
// Disable interrupts so that we are not rescheduled
// while reading proc from the cpu structure
struct proc*
myproc(void) {
  struct cpu *c;
  struct proc *p;
  pushcli();
  c = mycpu();
  p = c->proc;
  popcli();
  return p;
}
```

해당 함수는 앞에서 보았듯이 `struct proc *`를 return 하는 것으로 알 수 있고, 함수 바로 위의 주석을 해석해보면 **"cpu structure에서 process를 읽어오는 동안 cpu의 reschedule을 하지 않기 위해 interrupts를 Disable 한다."** 라고 해석해 볼 수 있습니다.

cpu에서 현재 수행중인 process의 정보를 읽어와야 하는데 이때 interrupt가 발생하여 context switch를 통해 다른 process로 이동한다면(cpu reschedule), 현재 process의 정보가 아닌 다른 process의 정보를 읽어올 수 있기 때문에 interrupt를 Disable 한다고 이해하였습니다.

이 주석을 통해 해당 함수의 수행을 예상해보면, 
먼저 `struct cpu *c;` 코드에서 process의 정보를 저장하는 `struct proc` 처럼 **cpu의 정보를 저장하는** `struct cpu`가 존재함을 알 수 있습니다.

그리고  `pushcli();`를 통해 **cpu reschedule을 막기 위해 interrupt를 Disable하고**, `mycpu()` 함수를 통해 `myproc()` 함수와 비슷하게 현재 cpu 정보를 담고 있는 `struct cpu`를 가리키는 포인터를 return 하는 것으로 예상할 수 있고,
  
`p = c->proc;` 코드에서 `struct cpu` 구조체 내부에는 `struct proc * proc` 변수가 존재함을 알 수 있고 이를 p 변수에 대입하게 됩니다. 

따라서, 해당 코드의 수행이 끝나면 `p` 변수는 현재 수행중인 프로세스를 가리킬 것입니다.

그리고 `popcli();`를 통해 Disable된 interrupt를 다시 able한 상태로 복원하고 현재 프로세스의 정보가 저장된 `struct proc * p`를 return하게 됩니다.

그리고 바로 위에 아래와 같이 `mycpu()` 함수도 존재하는데,

```
// Must be called with interrupts disabled to avoid the caller being
// rescheduled between reading lapicid and running through the loop.
struct cpu*
mycpu(void)
{
  int apicid, i;
  
  if(readeflags()&FL_IF)
    panic("mycpu called with interrupts enabled\n");
  
  apicid = lapicid();
  // APIC IDs are not guaranteed to be contiguous. Maybe we should have
  // a reverse map, or reserve a register to store &cpus[i].
  for (i = 0; i < ncpu; ++i) {
    if (cpus[i].apicid == apicid)
      return &cpus[i];
  }
  panic("unknown apicid\n");
}
```

주석을 보면 `lapicid()` 함수를 호출 중에 caller가 reschedule 되는 것을 피하기 위해 interrupt를 disable한 상태에서 call을 하라고 되어있는데, 이를 통해 `pushcli()` 함수와 `popcli()` 함수에 대해 더욱 더 앞에서 했던 예상이 확실해짐을 알 수 있습니다.

그럼 이제 `myproc()` 함수는 현재 수행 중인 process의 정보를 담은 구조체 포인터를 return하는 함수라고 예상한 것을 확실시 한 후 `proc.h` 파일에서 `struct proc`와 `struct cpu` 구조체를 살펴보도록 하겠습니다.

## `proc.h`

해당 파일을 열어보면, 아래와 같이 우리가 예상했던 `struct cpu`와 `struct proc` 구조체가 존재함을 확인할 수 있습니다.

```
// Per-CPU state
struct cpu {
  uchar apicid;                // Local APIC ID
  struct context *scheduler;   // swtch() here to enter scheduler
  struct taskstate ts;         // Used by x86 to find stack for interrupt
  struct segdesc gdt[NSEGS];   // x86 global descriptor table
  volatile uint started;       // Has the CPU started?
  int ncli;                    // Depth of pushcli nesting.
  int intena;                  // Were interrupts enabled before pushcli?
  struct proc *proc;           // The process running on this cpu or null
};

...

// Per-process state
struct proc {
  uint sz;                     // Size of process memory (bytes)
  pde_t* pgdir;                // Page table
  char *kstack;                // Bottom of kernel stack for this process
  enum procstate state;        // Process state
  int pid;                     // Process ID
  struct proc *parent;         // Parent process
  struct trapframe *tf;        // Trap frame for current syscall
  struct context *context;     // swtch() here to run process
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)
};

// Process memory is laid out contiguously, low addresses first:
//   text
//   original data and bss
//   fixed-size stack
//   expandable heap
```

`struct cpu`에서 우리가 주목할 코드는 `struct proc *proc; // The process running on this cpu or null` 코드입니다.

우리가 앞에서 `proc.c` 파일을 보며 예상했듯이 `struct cpu`에는 **현재 cpu에서 running 중인 process를 가리키는** `struct proc *proc`가 존재한다는 것을 확인할 수 있고,

앞에서 예상했듯이 `struct proc`는 process의 다양한 정보를 담고 있는 구조체임을 확인할 수 있고, 아래와 같이 여기에는 현재 프로세스의 **pid와 parent process의 정보**가 존재함을 알 수 있습니다.

```
int pid;                     // Process ID
struct proc *parent;         // Parent process
```

이제 우리가 구현할 `getgpid()` 시스템 콜에 대한 충분한 구현 계획을 설립할 수 있는 단계가 되었습니다.

1. 먼저, 현재 process의 정보를 담고 있는 `struct proc` 구조체를 가리키는 point 변수(`struct proc * p`)를 return하는 함수인 `myproc()` 를 호출하여 현재 process의 정보를 저장합니다. 

2. 현재 process의 정보를 저장하는 코드를 작성하면 `struct proc *curproc = myproc();` 로 작성할 수 있고, parent process는 `sturct proc`에 `struct proc * parent`로 존재하기 때문에, 이를 통해 부모 프로세스를 받아오는 코드를 작성하면 `struct proc *parentproc = curproc->parent;`로 저장할 수 있습니다.

3. 그럼 마지막으로 조부모 프로세스를 저장하기 위해 `struct proc *gparentproc = parentproc->parent;`를 통해 앞에서 구한 parent process의 parent process를 저장합니다.

4. 이제 조부모 프로세스까지 구했으니 `struct proc` 구조체에 존재하는 `int pid`를 통해 조부모 프로세스의 pid를 구해와서 return 해주면 `gpid`를 return 하는 system call을 구현할 수 있을 것입니다. 해당 코드는 `return gparentproc->pid;`와 같습니다.

Implement 파트 이전에 구현 계획을 설립하며 간단히 바로 `getgpid()` 시스템콜을 구현할 수 있었습니다. 해당 코드들을 모아보면 아래와 같습니다.

```
// current process
struct proc* curproc = myproc();
  
// parent process 
struct proc* parentproc = curproc->parent;
  
// grand-parent process
struct proc* gparentproc = parentproc->parent;

// return gpid
return gparentproc->pid;
```

그럼 이제 시스템 콜 내부 구현 로직은 끝났으니 `getgpid()` 시스템 콜을 어디에 작성하고 어떻게 사용자 프로그램에서 사용할 수 있도록 시스템 콜에 등록할 수 있을지에 대해 계획하기 위해,

xv6에서 시스템 콜이 어떻게 구현되어 있는지 `syscall.c`, `syscall.h`, `sysfile.c`, `sysproc.c` 들을 살펴보며 알아보겠습니다. 

참고로 `sysfile.c` 파일은 확인했을 때, 해당 파일은 I/O와 같은 system call이 작성된 파일로 해당 파일은 **process**와 관련된 해당 프로젝트에 직접적인 관련이 크지 않고 아래에서 살펴볼 `syscall.c`, `syscall.h`, `sysproc.c`에서 xv6의 system call 구현에 대해 충분히 알아볼 수 있으므로 넘어가도록 하겠습니다.

## `syscall.h`

먼저, `syscall.h` 파일을 살펴보겠습니다. 해당 파일을 살펴보면 아래와 같은 코드가 작성되어 있고, 주석으로 **"시스템 콜 번호들"** 이라고 쓰여있습니다.

```
// System call numbers
#define SYS_fork    1
#define SYS_exit    2
#define SYS_wait    3
#define SYS_pipe    4
#define SYS_read    5
#define SYS_kill    6
#define SYS_exec    7
#define SYS_fstat   8
#define SYS_chdir   9
#define SYS_dup    10
#define SYS_getpid 11
#define SYS_sbrk   12
#define SYS_sleep  13
#define SYS_uptime 14
#define SYS_open   15
#define SYS_write  16
#define SYS_mknod  17
#define SYS_unlink 18
#define SYS_link   19
#define SYS_mkdir  20
#define SYS_close  21
```

system call은 위 파일에서 볼 수 있듯이 각 시스템 콜에 할당된 번호(number)에 따라 호출되는데, 일단 이 내용에 대해서는 `usys.S` 파일을 설명하며 조금 더 자세히 알아보도록 하겠습니다.

해당 파일을 통해 우리는 `getgpid()`시스템 콜을 등록할 때, `syscall.h` 파일에 매크로를 통해 `#define SYS_getgpid 22` 과 같이 우리가 정의한 `getgpid()` 시스템 콜의 번호를 마지막으로 사용한 21번 바로 뒤의 번호인 22번으로 지정해주면 되겠다고 계획할 수 있습니다.

## `syscall.c`

이제, `syscall.c` 파일을 살펴봅시다. `syscall.c`에는 아래의 코드 뿐만 아니라 위에 `int fetchint(uint addr, int *ip)`과 같은 많은 함수들이 존재하는데 해당 함수들의 주석을 읽어보면 system call을 위해 argument를 fetch해서 관리하는 것으로 이해할 수 있었습니다.

일단 해당 함수들은 이정도로 이해하고 나중에 중요하게 쓰이는 때가 오면 Implement나 다음 프로젝트에서 다시 더 깊이 설명하도록 하겠습니다. 

제가 주목한 코드는 아래의 부분입니다. 세 부분으로 나누어서 설명하도록 하겠습니다.

```
extern int sys_chdir(void);
extern int sys_close(void);
extern int sys_dup(void);
extern int sys_exec(void);
extern int sys_exit(void);
extern int sys_fork(void);
extern int sys_fstat(void);
extern int sys_getpid(void);
extern int sys_kill(void);
extern int sys_link(void);
extern int sys_mkdir(void);
extern int sys_mknod(void);
extern int sys_open(void);
extern int sys_pipe(void);
extern int sys_read(void);
extern int sys_sbrk(void);
extern int sys_sleep(void);
extern int sys_unlink(void);
extern int sys_wait(void);
extern int sys_write(void);
extern int sys_uptime(void);
```

가장 먼저 해당 부분을 살펴보면 `extern`을 통해 반환형이 `int`인 여러 **system call**을 해당 파일에서 사용하기 위해 가져오는 것을 볼 수 있습니다.

여기서 우리가 등록할 `getgpid()` 시스템 콜도 `sys_getgpid()` 형식으로 어떤 파일에 작성하여 해당 `syscall.c` 파일에 `extern int sys_getgpid(void);` 코드를 등록해주면 되겠다는 계획을 할 수 있습니다.

```
static int (*syscalls[])(void) = {
[SYS_fork]    sys_fork,
[SYS_exit]    sys_exit,
[SYS_wait]    sys_wait,
[SYS_pipe]    sys_pipe,
[SYS_read]    sys_read,
[SYS_kill]    sys_kill,
[SYS_exec]    sys_exec,
[SYS_fstat]   sys_fstat,
[SYS_chdir]   sys_chdir,
[SYS_dup]     sys_dup,
[SYS_getpid]  sys_getpid,
[SYS_sbrk]    sys_sbrk,
[SYS_sleep]   sys_sleep,
[SYS_uptime]  sys_uptime,
[SYS_open]    sys_open,
[SYS_write]   sys_write,
[SYS_mknod]   sys_mknod,
[SYS_unlink]  sys_unlink,
[SYS_link]    sys_link,
[SYS_mkdir]   sys_mkdir,
[SYS_close]   sys_close,
};
```

다음으로 바로 아래에 위치하는 코드를 보면, `int` 형을 반환하고 `argument`를 받지 않는 `void` 타입의 함수를 가리키는 포인터를 `array` 타입으로 선언하는 `static int (*syscalls[])(void)` 변수가 보입니다. 

해당 `array`는 index에 따라 위에서 `extern` 해온 함수들을 저장하는데, 예를 들어서 보면 `[SYS_fork] sys_fork,` 처럼 `[SYS_fork]` index에 `sys_fork` 함수를 저장하는 것을 볼 수 있습니다.

여기서 `SYS_fork`는 위에 `syscall.h`에서 매크로로 정의되어 있듯이 **system call numbers** 인데, 여기서는 해당 번호가 index로 쓰이는 것을 알 수 있습니다. 

확인해보면 `syscall.c` 파일에 `#include "syscall.h"`로 해당 헤더 파일을 include 하는 것을 알 수 있습니다.

그럼 우리도 여기서 똑같이 우리가 등록할 `sys_getgpid` 시스템 콜을 앞에서 등록하려고 계획했던 `#define SYS_getgpid 22`에 따라 해당 `syscalls` 함수 포인터 배열에 추가하면 되겠다고 계획할 수 있습니다.

`[SYS_getgpid] sys_getgpid,`가 해당 코드가 될 것입니다.

```
void
syscall(void)
{
  int num;
  struct proc *curproc = myproc();

  num = curproc->tf->eax;
  if(num > 0 && num < NELEM(syscalls) && syscalls[num]) {
    curproc->tf->eax = syscalls[num]();
  } else {
    cprintf("%d %s: unknown sys call %d\n",
            curproc->pid, curproc->name, num);
    curproc->tf->eax = -1;
  }
}
```

마지막으로 해당 부분을 보겠습니다.

이름부터 `syscall`인 것을 보아 system call을 호출하는 것과 직접적으로 연관이 된 함수라고 예상할 수 있었습니다.

먼저 `struct proc *curproc = myproc();`에서 앞에서 설명했듯이 `curproc`를 현재 process를 가리키도록 하고, `num`에 `curproc->tf->eax`를 통해 `proc` struct에 저장된 `tf`가 가리키는 struct에 저장된 `eax`라는 `int` 형 변수를 저장합니다.

그럼 `tf`가 무엇인지 `proc.h`에 저장되있는 `struct proc`로 이동하여 한번 확인해봅시다.

살펴보면, 해당 구조체 내부에 `struct trapframe *tf; // Trap frame for current syscall`라는 코드가 존재합니다. 

`tf`는 `struct trapframe`을 가리키는 포인터였고, 다시 해당 `trapframe`이 어디있을까 include된 헤더 파일들부터 하나씩 찾아보니 `x86.h`라는 파일에서 `struct trapframe`에 대한 정의를 확인할 수 있었습니다.

해당 struct의 길이가 길어서 일부만 작성해보면,

```
//PAGEBREAK: 36
// Layout of the trap frame built on the stack by the
// hardware and by trapasm.S, and passed to trap().
struct trapframe {
  // registers as pushed by pusha
  uint edi;
  uint esi;
  uint ebp;
  uint oesp;      // useless & ignored
  uint ebx;
  uint edx;
  uint ecx;
  uint eax;

  // rest of trap frame
  ushort gs;
  ...
};
```
으로 수많은 register의 정보들을 담고 있는 것을 볼 수 있고, 주석을 살펴보면, **"하드웨어나 `trapasm.S`에 의해 스택에 built되는 trap frame의 레이아웃이고 이는 `trap()` 함수에 전달된다."** 라고 되어있습니다.

**"trap"** 에 대해서는 뒤에서 `usys.S` 파일에 대해 설명하면서 더 자세히 살펴보겠습니다. 

여기서는 `trapframe`을 일단 레지스터의 정보를 저장하는 구조체라고 생각한 다음, 원래 보고 있었던 `syscall` 함수에 대해 다시 집중해서 보도록 하겠습니다.

앞에서 보던 코드에서는 `num`에 현재 `trapframe`에 저장된 레지스터 중 하나인 `eax`값을 저장합니다.

그리고, `if(num > 0 && num < NELEM(syscalls) && syscalls[num])` 조건을 만족하면, 우리가 위에서 정의했던 `syscalls` 함수 포인터의 `num` index에 저장된 함수를 가리키는 포인터를 `eax`에 대입함을 알 수 있습니다.

해당 조건에서 `NELEM`의 정의를 살펴보기 위해 include된 헤더 중 `defs.h`를 찾아가보면 아래와 같은 정의가 있습니다.

```
// number of elements in fixed-size array
#define NELEM(x) (sizeof(x)/sizeof((x)[0]))
```

여기서 NELEM은 고정된 array의 elements 개수임을 알 수 있고, `num`이 `syscalls` 배열의 element 개수보다 작아야 함을 알 수 있습니다. 이는 당연히 `num`이 정의된 시스템 콜 번호의 범위를 넘어서면 안되기 때문이라고 예상할 수 있습니다.

이를 통해 `num`에 저장된 `eax`는 우리가 `syscall.h`에서 정의한 **system call numbers**이고, 해당 number에 해당되는 시스템콜의 주소를 다시 `eax`에 대입한다는 것을 알 수 있습니다. 

그럼 이에 대한 시스템 콜 호출 내용 또한 뒤의 `usys.S` 파일에 대해 설명하며 조금 더 자세히 알아보고, 이제 해당 파일을 통해 우리가 `getgpid()` 시스템 콜을 어떻게 등록해야 할지에 대해 계획할 수 있었습니다.

## `sysproc.c`

마지막으로 `sysproc.c` 파일을 살펴보면, 우리가 `getgpid()` 시스템 콜을 어디에 작성해야할지 알 수 있습니다.

해당 파일을 살펴보면 `sys_`로 시작되는 수많은 시스템콜들이 존재하고 우리가 구현할 시스템콜과 유사하지만 자신의 pid를 return하는 아래의 `sys_getpid` 시스템 콜도 존재합니다.

이 시스템 콜을 사용하면 유저 프로그램의 수행에서 현재 process의 pid를 출력하는 것을 대신할 수 있을 것이므로 반가운 시스템 콜이고, 우리가 구현할 sys_getgpid 시스템 콜에도 많은 도움을 줄 수 있을 것입니다.

```
int
sys_getpid(void)
{
  return myproc()->pid;
}
```

해당 시스템 콜의 내용을 통해 우리는 여기서 우리가 위에서 계획한 `getgpid()` 시스템 콜의 구현이 잘 계획되었다고 알 수 있고 해당 파일에 작성하면 되겠다는 것을 계획할 수 있습니다.

`sysproc.c`인 만큼 프로세스의 관련된 시스템 콜이 모여있는 파일이니까요.

그럼 앞에서 작성했던 코드의 내용을 `sys_getgpid`라는 이름의 함수로 시스템 콜을 작성하도록 하겠습니다. 다른 시스템 콜과의 통일성과 위에서 `syscall.c`나 `syscall.h`에도 `sys_getgpid`라는 이름으로 시스템 콜을 등록할 계획을 새웠기 때문입니다.

그럼 코드는 아래와 같고, `sysproc.c` 파일의 가장 하단에 작성하였습니다.

```
// my sys_getgpid
// return grand-parent process id(gpid)
int 
sys_getgpid(void)
{
  // current process
  struct proc* curproc = myproc();
  
  // parent process 
  struct proc* parentproc = curproc->parent;
  
  // grand-parent process
  struct proc* gparentproc = parentproc->parent;

  // return gpid
  return gparentproc->pid;
}
```

## 유저 프로그램 구현 계획

앞의 과정에서 프로젝트에서 구현해야 했던 `getgpid()` 시스템 콜을 `sys_getgpid`라는 이름으로 구현하는 계획까지 완료하였고, 이 시스템 콜을 `syscall.h`와 `syscall.c`에 등록하는 것까지 완료하였습니다.

하지만, 유저 프로그램에서 해당 시스템 콜을 사용할 수 있도록 하는 것은 추가 과정을 더 거쳐야 합니다. 

그렇지 않고 `sys_getgpid()`를 그대로 사용하면 아래처럼 오류가 발생합니다.

<img width="985" alt="image" src="https://github.com/juhyeongkim527/ELE3021/assets/138116436/54fef1ae-fe59-4aec-9fe2-33fb1d20d6db">

2번째 실습 시간에서도 다뤘듯이 해당 파일을 유저 프로그램에서 사용하기 위해서는 `user.h` 파일과 `usys.S` 파일에 해당 시스템 콜을 추가적으로 등록해주는 것이 필요합니다.

그럼 유저 프로그램에 해당 시스템 콜을 어떻게 등록해야 할지에 대해 계획해보도록 하겠습니다.

## `usys.S`

해당 파일의 내용을 살펴보며 우리가 등록한 시스템 콜이 유저 프로그램에서 어떻게 호출될 수 있는지에 대해 자세히 알아보고, 유저 프로그램에서 시스템 콜을 호출하기 위한 구현 계획을 세워보겠습니다.

```
#include "syscall.h"
#include "traps.h"

#define SYSCALL(name) \
  .globl name; \
  name: \
    movl $SYS_ ## name, %eax; \
    int $T_SYSCALL; \
    ret

SYSCALL(fork)
SYSCALL(exit)
...
SYSCALL(uptime)
```

이렇게 해당 파일에서는 `syscall.h` 와 `traps.h` 헤더 파일들을 include하고 매크로로 `SYSCALL(name)` 어셈블리 코드를 등록해두었습니다.

매크로에 등록된 어셈블리 코드에 대해 분석해보도록 하겠습니다.

해당 매크로에 `name`이라는 argument를 전달하면 어셈블리 코드가 정의됩니다.

예를 들어서, `SYSCALL(fork)`를 기준으로 해당 매크로는 어떤 어셈블리 코드를 생성하는지 아래에서 확인하며 분석해보도록 하겠습니다.

```
.globl fork;
fork:
  movl $SYS_fork, %eax;
  int $T_SYSCALL;
  ret
```

이렇게 `name`에 `fork`가 들어오게 되면 `eax` 레지스터에 `SYS_fork` 값이 전달되고, `T_SYSCALL` 번호의 interrupt를 발생시킵니다.

우리는 interrupt를 통해 system call이 발생한다는 것을 알고 있고, 앞에서 `syscall.c`파일을 보며 설명했듯이 `syscall()` 함수에서 `eax`에 저장된 시스템 콜 번호를 통해, 다시 `eax`에 해당 시스템 콜을 가리키는 포인터를 저장한다는 것을 알 수 있었습니다.

이를 종합하여 해당 어셈블리 코드에 대해서 자세히 이해할 수 있을 것이고, `SYS_name`에 대한 정보는 앞에서 `syscall.h`에서 매크로로 정의했던 것을 떠올리며 `syscall.h`이 include된 이유에 대해 알 수 있습니다.

그럼 `T_SYSCALL`은 무엇이고, 어디에 정의되어 있으며 해당 번호로 interrupt를 발생시켰을 때, 시스템 콜이 호출되는 이유는 무엇일까요 ?

먼저 include된 `traps.h` 헤더 파일을 살펴보면 아래와 같이 `T_SYSCALL`에 대한 매크로 뿐만 아니라 더 많은 매크로들이 존재합니다.

```
// x86 trap and interrupt constants.

// Processor-defined:
#define T_DIVIDE         0      // divide error
#define T_DEBUG          1      // debug exception
#define T_NMI            2      // non-maskable interrupt
#define T_BRKPT          3      // breakpoint
#define T_OFLOW          4      // overflow
#define T_BOUND          5      // bounds check
#define T_ILLOP          6      // illegal opcode
...

// These are arbitrarily chosen, but with care not to overlap
// processor defined exceptions or interrupt vectors.
#define T_SYSCALL       64      // system call
...
```

일단 `T_SYSCALL`은 64번으로 등록되어 있는 것을 알 수 있는데, 이외의 매크로들은 무엇을 의미할까요 ?

바로 앞에서 `syscall.c`에서 봤던 **trap**과 관련된 내용입니다.

interrupt를 통해 시스템 콜만 호출되는 것이 아닌 `exception`을 호출하기도 합니다.

예를 들어, `#define T_DIVIDE  0  // divde error`을 보면 만약 사용자가 어떤 값을 0으로 나누었을 때, `exception`을 호출하기 위해 0번으로 interrupt를 발생시키면 해당 `exception`이 수행될 수 있는 것이죠.

그래서 `traps.h`에는 `system call`, `trap`, `fault`, `abort` 에 대한 여러 매크로가 존재하고 interrupt 번호에 따라 이들을 호출하게 됩니다.

그럼 이제 `int $T_SYSCALL;`는 시스템 콜을 호출하는 interrupt를 발생시키는 것이구나라는 것을 이해할 수 있을 것이며, 우리가 작성한 `sys_getgpid` 시스템 콜을 유저 프로그램에서 사용하기 위해서 **해당 파일에 `SYSCALL(getgpid)` 매크로를 등록해주면** 유저 프로그램에서 `getgpid()` 함수를 호출할 때 `getgpid`라는 `name`이 `SYSCALL(name)`의 `argument`로 전달되어 해당 시스템 콜이 호출될 수 있을 것입니다.

그 과정을 정리하면 아래 이미지와 같습니다.

<img width="836" alt="image" src="https://github.com/juhyeongkim527/ELE3021/assets/138116436/5cd2ebc4-d03b-49ed-b530-840dc24b3edc">

user program에서 호출하는 `open();`을 `getgpid();`로 바꾸어 과정을 설명해봅시다.

1. 먼저 유저 프로그램에서 `getgpid();`를 호출하면, `usys.S`에 등록할 `SYSCALL(getgpid)`매크로를 통해 `eax`에 우리가 `syscall.h`에서 등록한 `SYS_getgpid` 시스템 콜 번호가 전달되고 시스템 콜을 호출하는 interrupt가 발생할 것입니다.

2. 그럼 `trap.c`를 통해 interrupt 정보들이 담겨 있는 테이블인 **IDT(Interrupt Descriptor Table)** 를 참조하여 `trap.c`에서 앞에서 본 `syscall.c` 파일에서 설명한 `syscall()` 함수를 호출 하기 전 스택에 현재 레지스터들을 저장합니다.

3. 이후 `vector64` 어셈블리 코드에서, 시스템 콜 번호인 `"64"`번을 스택에 `push`하고 `alltraps`로 점프하여 `trapasm.S` 파일에서 `call trap`을 수행하면 `trap.c` 파일의 `trap()` 함수로 이동합니다.

4. 그럼 이후 이제 `trap.c` 파일의 `trap()` 함수에서 `syscall()` 함수를 호출하게 되면 앞에서 설명했듯이 `eax`에 저장된 `SYS_getgpid` 시스템 콜 번호를 통해 우리가 `sysproc.c`에서 정의한 `sys_getgpid()` 시스템 콜을 가리키는 주소가 저장될 것이므로 성공적으로 유저 프로그램에서 `sys_getgpid()` 시스템 콜이 호출되게 될 것입니다.

**IDT**와 `trap.c`, 그리고 `trapasm.S`에 관해서는 세 번째 실습 시간에 다음 두 번째 프로젝트에서 쓰일 것이라고 말씀해주시기도 하셨고, 해당 내용에 대해 수업과 실습, 그리고 다음 프로젝트 때 더욱 더 정확하고 깊이 이해하여 자세한 설명을 추가하도록 하겠습니다.

## `user.h`

이제 `usys.S`에서 `sys_getgpid()`를 호출하기 위해 `sys_`뒤의 `name`을 호출해야 한다는 것을 알 수 있기 때문에 이제 유저 프로그램에서 사용할 수 있는 시스템 콜들이 선언되어 있는 `user.h` 헤더 파일에 `sys_getgpid`에서 `sys_`를 뺀 `getgpid`이름의 시스템 콜을 선언해주면 됩니다.

`user.h` 파일을 보면 아래와 같이 시스템 콜들이 선언되어 있는데 바로 그 아래에 똑같이 `int getgpid(void);`를 선언해주면 되겠다고 계획할 수 있습니다.

```
// system calls
int fork(void);
int exit(void) __attribute__((noreturn));
int wait(void);
...
```

# Implement

이제 Design에서 설명하며 세웠던 구현 계획을 바탕으로 `sysproc.c`, `syscall.c`, `syscall.h`, `user.h`, `usys.S`에 시스템 콜을 등록하고 `project01.c`라는 실행 파일을 생성할 소스 코드를 작성하여 xv6에서 해당 유저 프로그램이 컴파일 될 수 있도록 `Makefile`을 수정한 내용을 설명하도록 하겠습니다.

## `sysproc.c`

이번 시스템 콜은 간단했기 때문에 Design 파트에서 이미 구현 계획을 세우며 구현까지 끝내버려서 구현한 `sys_getgpid()` 시스템 콜의 내용만 보여드리고 넘어가도록 하겠습니다.

해당 코드는 파일의 93번째 줄에 위치합니다.

```
// my sys_getgpid
// return grand-parent process id(gpid)
int 
sys_getgpid(void)
{
  // current process
  struct proc* curproc = myproc();
  
  // parent process 
  struct proc* parentproc = curproc->parent;
  
  // grand-parent process
  struct proc* gparentproc = parentproc->parent;

  // return gpid
  return gparentproc->pid;
}
```

## `syscall.c`

해당 파일도 위의 `syscall.c`와 마찬가지로 이미 Design에서 구현 계획과 함께 구현에 대한 설명이 다 되었기 때문에 작성된 코드를 다시 보여드린 후 넘어가도록 하겠습니다. 

해당 코드는 파일의 106번째 줄과 130번째 줄에 위치합니다.
```
extern int sys_getgpid(void);

...

static int (*syscalls[])(void) = {
[SYS_fork]    sys_fork,
...
[SYS_getgpid] sys_getgpid,
};
```

## `syscall.h`

해당 파일도 마찬가지로 이미 Design에서 구현 계획과 함께 구현에 대한 설명이 다 되었기 때문에 작성된 코드를 다시 보여드린 후 넘어가도록 하겠습니다. 

해당 코드는 파일의 23번째 줄에 위치합니다.
```
// System call numbers
#define SYS_fork    1
#define SYS_exit    2
...
#define SYS_close  21
#define SYS_getgpid 22
```

## `user.h`

해당 파일도 마찬가지로 이미 Design에서 구현 계획과 함께 구현에 대한 설명이 다 되었기 때문에 작성된 코드를 다시 보여드린 후 넘어가도록 하겠습니다. 

해당 코드는 파일의 26번째 줄에 위치합니다.

```
// system calls
int fork(void);
...
int getgpid(void);
```

## `usys.S`

해당 파일도 마찬가지로 이미 Design에서 구현 계획과 함께 구현에 대한 설명이 다 되었기 때문에 작성된 코드를 다시 보여드린 후 넘어가도록 하겠습니다. 

해당 코드는 파일의 32번째 줄에 위치합니다.

```
#define SYSCALL(name) \
  .globl name; \
  name: \
    movl $SYS_ ## name, %eax; \
    int $T_SYSCALL; \
    ret

SYSCALL(fork)
...
SYSCALL(getgpid)
```

## `project01.c`

이제 실행 결과를 출력할 유저 프로그램에 대해 설명하도록 하겠습니다.

프로젝트에서 요구하는 유저 프로그램의 실행 파일은 **`자신의 학번(studentId)`**, **`pid`**, **`gpid`** 를 출력하는 것입니다.

학번은 `int studentId` 변수에, `pid`는 `int pid` 변수에, `gpid`는 `int gpid` 변수에 저장하면 될 것이고, `getpid()`는 유저 프로그램에서 사용할 수 있도록 이미 xv6에서 `user.h`와 `usys.S`에 등록되어 있습니다.
`getgpid()`도 우리가 위에서 유저 프로그램에서 사용할 수 있도록 등록했기 때문에 해당 시스템 콜을 통해 값을 Return 해올 수 있을 것입니다.

그 전에 우리가 정의한 시스템 콜 뿐만 아니라 평소 c언어에서 사용하던 `printf` 함수를 사용하기 위해 `#include "user.h"`와 `user.h`에서 `uint` 타입을 사용하기 때문에 이 타입이 정의되어 있는 `types.h` 헤더 파일도 `#include "types.h"`를 해줍니다.

`stat.h` 헤더 파일을 include하는 것에 대해서는 궁금증이 생겨 Trouble Shooting에서 다루도록 하겠습니다.

그리고 `user.h` 와 xv6의 `printf.c` 파일을 보면 `printf` 함수에서 첫 번째 `argument`로 `int fd`를 가지기 때문에 화면에 출력해주기 위해서는 표준 출력을 나타내는 **STDOUT file-descriptor** `**"1"**` 을 보내면 됩니다. 이후 파일 포맷은 c언어에서 사용하는 `libc`의 `printf`와 동일하게 사용하면 됩니다.

그럼 작성한 유저 프로그램인 `project01.c`의 코드를 아래에 보여드리고 다음으로 넘어가도록 하겠습니다.

```
#include "types.h"
#include "stat.h"
#include "user.h"

int
main(int argc, char *argv[])
{
    int studentId = 2021093518;
    int pid = getpid();
    int gpid = getgpid();

    printf(1, "My student id is %d\n", studentId);
    printf(1, "My pid is %d\n", pid);
    printf(1, "My gpid is %d\n", gpid);
    exit();
}
```

## `Makefile`

이제 실제로 우리가 만든 시스템 콜과 유저 프로그램을 실행시키기 위해 `Makefile`에 우리가 실행할 파일을 등록해보도록 하겠습니다.

`getgpid` 시스템 콜은 새로운 파일을 생성하지 않고 `sysproc.c`에 작성해두었기 때문에 우리는 새로 만든 유저 프로그램인 `project01.c`만 등록해주면 됩니다.

코드 184번째 줄과 코드 254번째 줄에서 해당 코드를 확인할 수 있습니다.

```
UPROGS=\
	_cat\
        ...
	_project01\
...

EXTRA=\
	mkfs.c ulib.c user.h cat.c echo.c forktest.c grep.c kill.c\
	ln.c ls.c mkdir.c rm.c stressfs.c usertests.c wc.c zombie.c\
	printf.c umalloc.c project01.c\
	README dot-bochsrc *.pl toc.* runoff runoff1 runoff.list\
	.gdbinit.tmpl gdbutil\
```

# Result

이제 실행 결과를 살펴봅시다. 실행 파일인 `project01`을 생성하기 위해서는 아래의 과정을 거쳐야 합니다.

1. `xv6-public` Directory로 이동하여 terminal에 `make` 입력

2. terminal에 `make fs.img` 입력

3. 터미널에 `./bootxv6.sh` 입력

해당 순서를 마치면 이제 xv6가 부팅됩니다. xv6에 존재하는 `ls` 명령어를 통해 파일 리스트를 살펴보면, 아래에 `project01` 실행 파일이 보이고 이제 `./project01`을 통해 실행해보면 아래의 결과가 출력됩니다.

<img width="967" alt="image" src="https://github.com/juhyeongkim527/ELE3021/assets/138116436/24e898bc-6237-4f28-9bc1-c4fa6ef2ff1b">

근데 아래의 결과를 보면 과제 명세서의 예시와 다르게 `pid`가 4가 나오고 `gpid`는 1이 나오는 것을 알 수 있습니다.

다시 한번 `./project01`을 입력하면, `pid`가 5가 나오고 `gpid`는 여전히 1인 것을 알 수 있습니다.

그리고 `ls`를 입력 후 `./project01`을 입력하면 `pid`가 7이 나오고 `gpid`는 여전히 1인 것을 알 수 있습니다.

<img width="428" alt="image" src="https://github.com/juhyeongkim527/ELE3021/assets/138116436/2dba0eb0-8cf6-47ab-aa0b-cc9b944cc0e5">

`ls`도 하나의 process이기 때문에 생성할 때 마다 `fork()` 콜으로 프로세스가 생성되고 `./project`가 생성될 때마다도 `fork()` 콜을 통해 프로세스가 생성되서 그럴 것이라고 예상할 수 있습니다. 

이에 대해서 Trouble Shooting에서 더 자세히 설명해보도록 하겠습니다.

# Trouble Shooting 

## `pid`와 `gpid` 값

앞에서 설명했듯이 `pid`가 계속 바뀌는데 `gpid`는 고정되는 이유에 대한 궁금증이 생겨서 이 궁금증을 Trouble Shooting에서 다루어 보도록 하겠습니다.

저는 해당 궁금증을 테스트해보기 위해 조부모 프로세스의 id 뿐만 아니라 부모 프로프로세스의 id도 출력하도록 `getppid()` 시스템 콜을 같은 방식으로 등록하고 `project01.c`을 수정해서 테스트 해보았습니다.

`sys_getgpid` 시스템 콜의 정의와 수정한 `project01.c` 파일은 아래와 같고, 시스템 콜을 등록하는 과정은 생략하였습니다.

```
// my sys_getppid
// return parent process id(ppid)
int 
sys_getppid(void)
{
  // current process
  struct proc* curproc = myproc();
  
  // parent process 
  struct proc* parentproc = curproc->parent;

  // return ppid
  return parentproc->pid;
}
```

```
#include "types.h"
#include "stat.h"
#include "user.h"

int
main(int argc, char *argv[])
{
    int studentId = 2021093518;
    int pid = getpid();
    int ppid = getppid();
    int gpid = getgpid();
    
    printf(1, "My student id is %d\n", studentId);
    printf(1, "My pid is %d\n", pid);
    printf(1, "My ppid is %d\n", ppid);
    printf(1, "My gpid is %d\n", gpid);
    exit();
}
```

실행 결과는 아래와 같습니다.

<img width="830" alt="image" src="https://github.com/juhyeongkim527/ELE3021/assets/138116436/e94e8208-8c0e-47b1-95c8-c0f9c4206655">

이렇게 테스트 해보니 해당 궁금증에 대해 명확히 이해할 수 있었습니다.

먼저, xv6 부팅 후 바로 `./project01`으로 실행 파일을 생성하면 `pid`는 **"3"** 이 나오고, 다시 한번 `./project01`으로 실행 파일을 생성하면 `pid`는 **"4"** 가 나오게 됩니다.

하지만 여기서, `ppid`와 `gpid`는 변하지 않는데, 그 이유에 대해 이해한 것을 설명하겠습니다.

먼저 xv6가 부팅한 후 직후에는 바로 `init process`가 생성됩니다. 

xv6는 맨 처음에 설명했듯이 **유닉스 계열** OS이기 때문에 `init process`의 `pid`는 **"1"** 이 됩니다.

해당 `init` 프로세스는 곧바로 우리가 `command`를 입력할 수 있도록 `fork()` 콜을 통해 `shell process`을 생성하는데 해당 쉘 프로세스의 `pid`가 **"2"** 가 될 것입니다.

그럼 이제 이해가 됩니다. 

`pid`가 2인 쉘 프로세스는, 사용자가 `./project01`를 입력할 때 마다  `fork()` 콜을 통해 새로운 `project01`이라는 실행 프로그램에 대한 자식 프로세스를 생성하고, `ls`를 입력할 때도 마찬가지로 `ls` 프로그램에 대한 자식 프로세스를 생성할 것입니다. 

따라서, `project01`와 `ls` 프로세스의 부모 프로세스는 항상 `shell` 프로세스이게 되고, 조부모 프로세스는 `init` 프로세스이게 되기 때문에 `ppid`와 `gpid`는 **"2", "1"** 로 변하지 않고, 새로 생성된 자식 프로세스의 `pid`는 이전에 생성한 자식 프로세스의 `pid`에 **"+1"** 을 하여 위의 결과 처럼 차례대로 `pid`가 증가하는 결과를 확인할 수 있을 것입니다.

## `stat.h`

Implement에서 `project01.c` 소스 파일을 작성하는 과정에서 두 번째 실습에서 유저 프로그램을 작성하는 부분의 내용을 참고하였는데, 해당 실습에서는 `include "stat.h"`를 통해 `stat.h` 헤더 파일을 include하였습니다.

그런데 해당 `stat.h` 파일을 include 해주는 이유가 무엇인지 궁금증이 생겼습니다.

`stat.h` 파일을 살펴보면, 아래와 같습니다.
```
#define T_DIR  1   // Directory
#define T_FILE 2   // File
#define T_DEV  3   // Device

struct stat {
  short type;  // Type of file
  int dev;     // File system's disk device
  uint ino;    // Inode number
  short nlink; // Number of links to file
  uint size;   // Size of file in bytes
};
```

해당 파일은 `stat` 구조체를 정의하고 매크로를 통해 파일 정보를 정의해둔 헤더 파일인 것 같은데, 정확히 해당 파일의 목적에 대해서는 찾아보아도 확실히 이해할 수는 없었습니다.

구글링을 하며 _stack overflow_ 사이트에 비슷한 질문이 있어서 찾아봤을 때, 답변을 통해 제가 추측한 사용 목적은 아래와 같습니다. [stack overflow링크](https://stackoverflow.com/questions/70410572/what-is-the-use-of-stat-h-in-cat-c-file-of-the-xv6-os)

`user.h` 파일에서 `int stat(const char*, struct stat*);`와 같이 `struct stat*`를 사용하는데, `types.h`를 include 해준 이유도 `uint`라는 타입을 사용하기 위해서였던 것처럼 해당 `stat.h` 파일도 같은 이유라고 추측하였습니다.

하지만, 아래와 같이 `types.h` 파일을 include 하지 않은 채로 `make fs.img`를 했을 때는 `uint` 타입을 찾지 못해서 오류가 발생하는 반면 `stat.h` 파일을 include 하지 않은 채로 `make`를 했을 때는 오류가 발생하지 않는 것에 대해서는 아직 명확한 이해를 하지 못하였습니다. 

<img width="598" alt="image" src="https://github.com/juhyeongkim527/ELE3021/assets/138116436/799a5047-2b3f-41b2-ba9d-76ee14b234c1">

앞으로 계속 수업과 실습을 듣고 운영체제와 xv6에 대해 더 깊이 공부를 하고 추가적인 프로젝트를 진행하며 더욱 `stat.h`파일 뿐만 아니라 나머지 `xv6-public` 디렉토리에 존재하는 파일들을 완전히 이해할 수 있도록 노력하겠습니다.