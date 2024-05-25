# Design

이번 과제는 xv6에서 **Light Weight Process(LWP)** 를 구현하고, pthread간 상호 배제를 보장하기 위한 **locking method**를 고안하는 것이 목표입니다. 먼저, LWP인 **thread**

를 구현하는 wiki를 작성한 후 **locking method**의 구현에 대한 wiki를 작성하도록 하겠습니다.

thread는 process와 달리 **stack** 영역 이외의 메모리 공간을 공유하기 때문에, 이를 위해 

1. **stack**은 thread 별로 따로 할당해주고,
2. **text, data, heap** 영역은 page table을 통해 공유할 수 있도록

구현할 계획입니다. 

이를 위해 기존 `proc.h` 파일의 `struct proc` 구조체에 thread와 관련된 변수를 추가하고, 과제에서 요구하는 `thread_create`, `thread_exit`, `thread_join` 시스템 콜을 구현하기 위해 실습 시간에 배운 주제 중 **lab07. User_Process_Execution** 강의 자료를 많이 참고하였습니다.

먼저, `thread_create` 를 구현하기 위해 process를 생성하고 새로운 실행 흐름으로 전환해주는 `fork` , `exec`시스템 콜을 참고하였습니다.

`fork` 시스템 콜에서 `allocproc` 부분에 thread를 alloc 하도록 수정할 계획이며,  `copyuvm` 은 새로운 page table을 복사하는 것이므로 page table을 복사하지 않고 공유하는 thread에서는 필요 없는 부분이라 변형할 계획이며, 

`exec` 시스템 콜에서 thread는 page table을 공유하여 **text, data, heap** 영역을 새로 할당할 필요가 없으므로 해당 부분을 제외하고, **stack** 영역 공간과 thread가 새로운 실행 흐름으로 전환하기 위해 필요한 argument를 **stack** 영역에 할당해주는 코드로 변형할 계획입니다.

그리고 process에서 `exec` 시스템 콜을 호출하는 것과 달리 `thread_create` 에서 지정한 `start_routine` 에서 시작할 수 있도록 `eip` 도 지정해주는 코드가 필요할 것입니다.

상세한 구현은 **Implement** 파트에서 코드와 함께 자세히 설명하도록 하겠습니다.

그리고, `thread_exit` 와 `thread_join` 시스템 콜은 xv6의 `exit` , `wait` 시스템 콜을 대부분 참고하여 구현할 계획이며, 역시 **Implement** 파트에서 코드와 함께 자세히 설명하도록 하겠습니다.

마지막으로, thread에서도 기존의 시스템 콜들이 올바른 의도에 따라 동작할 수 있도록 일부 시스템 콜을 수정해줘야 합니다.

하나씩 살펴보면,

1. `fork` 콜의 경우 thread의 내용을 완전히 복사하여 새로운 process를 생성할 수 있도록 하면 되는데, 이는 기존 `fork` 콜의 루틴대로 thread의 page table을 복사하면 되므로 크게 수정할 필요가 없을 것이라고 생각됩니다.
2. `exec` 콜의 경우 thread가 실행되면 해당 thread가 공유하는 모든 thread들이 정리되고 그 중 하나의 스레드에서 새로운 프로세스가 시작해야 하므로, 한 thread를 제외하고 모든 thread를 정리하는 부분을 추가적으로 구현해야 할 것입니다.
3. `sbrk` 콜의 경우 thread의 메모리 할당이 겹치지 않고 공유할 수 있도록 구현해야 하는데, 처음 구현 계획에서는 `thread_create` 시스템 콜에서 서로 page_table을 공유하기 때문에, 수정하지 않아도 될 것이라고 예상했지만, **text, data** section과 달리 **heap** section은 실행 중 크기가 변하기 때문에 이를 대처하는 부분이 필요하게 되어 추가적으로 구현하게 되었습니다. **Implement** 파트와 **Trouble shooting** 파트에서 더 자세히 설명하도록 하겠습니다.
4. `kill` 콜의 경우 하나 이상의 thread가 kill 되면 `exec` 에서 처럼 모든 thread가 정리되어야 하므로 이 내용을 구현해줘야 합니다. xv6에서 `kill` 을 통해 `struct proc`의 `killed` 변수가 1로 설정되면 `exit` 를 통해 종료되고, test 파일에서 thread에서 `exit` 가 올바르게 동작하는 것을 테스트하기 때문에, `exit` 함수를 수정하여 `kill` 의 구현이 자연스럽게 `exit` 구현에 포함되도록 `exit` 함수를 수정하여 구현하였습니다.
5. `sleep` 과 `pipe` 시스템 콜의 경우 수정하지 않았습니다.
각 thread는 별도의 `struct proc` 자료형으로 선언되어 관리되기 때문에 해당 시스템 콜이 수정하는 값들이 thread를 추가한다고 영향을 주지 않기 때문입니다.

**Design** 파트에서 구현할 계획을 더욱 상세하게 **Implement** 파트에서 구체화해보도록 하겠습니다.

# Implement

## 1.  thread 선언

### `proc.h`

해당 파일에 아래와 같이 thread를 다루기 위한 멤버 변수들을 추가하였습니다.

```c
struct proc {
	...
	...

  int is_thread;               // 해당 proc이 thread 인지 아닌지 저장
  thread_t tid;                // thread의 id를 저장
  struct proc *master_thread;  // thread의 master_thread를 가리킴
  void *retval;                // thread의 return value
};
```

그리고, `tid` 를 지정하는 자료형인 `thread_t` 는 아래 파일에 `int` 자료형으로 지정하였습니다.

`tid` 의 범위가 기존 xv6의 `pid`처럼 `unit` 자료형의 범위까지 필요하지 않을 것이라고 판단하여 `int` 자료형으로 선언하였습니다.

### `types.h`

```c
typedef int thread_t; // thread를 가리키는 thread_t 자료형을 지정(해당 자료형으로 tid를 저장하므로 int형으로 지정)
```

## 2. thread 구현

### `allocproc`

**thread**는 전부 `thread_create` 에서 할당하도록 구현하였기 때문에, `fork` 콜을 통해 **process만을** 할당하는 `allocproc` 함수에서는 thread와 process를 구분하기 위해 아래와 같이 `is_thread` 변수만 0으로 초기화하는 코드 한줄을 추가하였습니다.

```c
...
found:
  p->state = EMBRYO;
  p->pid = nextpid++;
  p->is_thread = 0; 
  // thread와 구분하기 위해 allocproc로 생성되는 process는 is_thread를 0으로 설정

  release(&ptable.lock);
...
```

### `thread_create`

해당 함수는 `fork` 함수와 내부에서 사용되는 `allocproc` , 그리고 `exec` 함수를 참고하여 구현하였습니다.

차례대로 코드와 함께 설명을 덧붙이도록 하겠습니다.

(앞으로 나올 아래의 설명들에서 주석이 pdf에 짤려서 제출한 코드와 주석 내용은 동일하지만 위치를 수정한 부분이 많이 존재합니다.)

```c
// ** allocproc를 변형해서 thread를 alloc 하는 부분 시작 **

struct proc *nt; // new thread
struct proc *curproc = myproc(); // parent process or thread
char *sp;

acquire(&ptable.lock);

for(nt = ptable.proc; nt < &ptable.proc[NPROC]; nt++)
  if(nt->state == UNUSED)
    goto found;

release(&ptable.lock);
return -1; // UNUSED 프로세스를 찾지 못한 경우 -1 리턴 (실패)
```

먼저, `allocproc` 의 첫부분과 동일하게 process 대신 thread를 할당하기 위해 `ptable`을 순회하며 `state`가 `UNUSED` 인 process를 찾아서 새롭게 할당할 thread인 `nt` 로 지정하고 `found` 로 이동합니다.

```c
found:
  nt->state = EMBRYO;
  nt->pid = curproc->pid; 
  // thread는 page table을 공유하기 위해 create한 process의 pid를 저장
  nt->tid = nexttid++;    
  // 가장 먼저 만들어진 thread의 tid는 1으로 설정하고 
  // pid처럼 tid를 1씩 증가하여 다음 thread에 할당
  *thread = nt->tid;      // thread_t *thread 변수에 할당한 tid 저장
  nt->is_thread = 1;      // thread를 할당했기 때문에 is_thread = 1으로 설정
  nt->parent = curproc;   // create한 process를 parent로 가짐

  if(curproc->is_thread == 0){    // create의 주체가 process인 경우
    nt->master_thread = curproc;  // create한 process를 master_thread로 가짐
  }
  else{ // create의 주체가 thread인 경우
    nt->master_thread = curproc->master_thread; 
    // create한 thread의 master_thread를 master_thread로 가짐 
    // (master_thread를 하나로 통일하기 위해)
  }

  release(&ptable.lock);
```

`found` 로 이동했다면, 위에서 찾은 `nt` 의 구조체(`struct proc`) 멤버 변수들을 thread에 맞게 설정해줍니다.

주석에 자세히 설명해두었기 때문에, 중요한 부분만 정리하면,

`thread_create` 를 호출한 thread는 자신을 create한 master_thread와, 같은 master_thread를 가지는 thread들과 **text, data, heap** section을 공유하기 때문에, page table에서 해당 section을 공유하기 위해 `curproc` 의 `pid`를 thread의 `pid` 로 가집니다.

그리고 `master_thread` 에 의해 thread 들이 관리되도록 하기 위해서, `curproc` 가 process인지 thread인지에 따라 `nt→master_thread`를 다르게 설정해주었습니다.

```c
// Allocate kernel stack.
if((nt->kstack = kalloc()) == 0){
  nt->state = UNUSED;
  return -1; // kernel stack을 alloc하지 못한 경우 UNUSED로 돌리고 -1 리턴 (실패)
}
sp = nt->kstack + KSTACKSIZE; // kernel stack 할당

// Leave room for trap frame.
sp -= sizeof *nt->tf; // trapframe 크기의 공간 할당
nt->tf = (struct trapframe*)sp; // thread의 trapframe을 가리키는 주소를 sp로 지정

// Set up new context to start executing at forkret,
// which returns to trapret.
sp -= 4; // trapret의 주소를 위한 공간 할당
*(uint*)sp = (uint)trapret; // trapret의 주소 저장

sp -= sizeof *nt->context; // context 크기의 공간 할당
nt->context = (struct context*)sp; // thread의 context를 가리키는 주소를 sp로 지정
memset(nt->context, 0, sizeof *nt->context); // context의 entry를 0으로 초기화
nt->context->eip = (uint)forkret; // context의 eip(return address)에 forkret을 저장

// ** 여기까지 allocproc()를 변형해서 thread를 alloc 하는 부분 끝 **
```

`nt->kstack` 에 `KSTACKSIZE` 의 kernel stack을 할당하고, `trapframe` , `context` , `forkret` , `trapret` 의 주소를 저장하는 부분입니다.

코드의 진행에 따라 순서를 명확히 확인할 수 있도록 주석에 자세한 설명을 추가하였습니다.

```c
// process fork와 달리 thread는 모든 page table을 복사해서 새로 만들 필요 없이 공유하면 되므로,
// copyuvm() 대신 master_thread와 page table을 공유하면 되고 
// 위에서 할당한 trapframe만 카피해오면됨
nt->pgdir = nt->master_thread->pgdir; 
// copyuvm() 대신 master_thread의 page table을 공유
*nt->tf = *nt->master_thread->tf;     
// 위에서 할당한 trapframe에 master_thread의 trapframe을 저장

// text, data, heap 영역은 page table을 통해 공유하고 stack만 thread 별로 가지면 되므로,
// ** exec()를 변형해서 메모리에 stack을 할당해주는 부분 시작 **
uint _sp;       
// stack 위치 지정을 편하게 하기 위해서 stack pointer 역할을 하는 _sp 변수 선언
uint ustack[2]; // fake return PC와 start_routine에 전달할 arg를 저장할 공간

nt->master_thread->sz = PGROUNDUP(nt->master_thread->sz); 
// 새로운 stack을 기존 nt->master_thread->sz 위에 쌓음 
// (가장 가까운 페이지 단위에 맞춰서 올림 처리)

if((nt->master_thread->sz = allocuvm(nt->master_thread->pgdir, nt->master_thread->sz, nt->master_thread->sz + 2*PGSIZE)) == 0){ 
  // 앞에서 새로 쌓은 nt->master_thread->sz에 새로운 stack frame을 할당
  nt->state = UNUSED; // 실패시 thread를 다시 UNUSED로 초기화해주고
  return -1; // -1 리턴
}

clearpteu(nt->master_thread->pgdir, (char*)(nt->master_thread->sz - 2*PGSIZE)); 
// 할당한 nt->master_thread->sz의 entry를 초기화
_sp = nt->master_thread->sz; // stack pointer를 할당한 nt->master_thread->sz 로 이동
```

앞에서 thread의 kernel stack을 할당해주는 부분을 끝내고, 이제 thread가 사용할 stack 공간을 할당해주는 작업을 시작합니다. 

`exec.c` 의 `exec` 함수에서 새로운 process image로 대체되기 때문에 이를 참고하여 구현하였습니다.

먼저, 앞에서 설명한 내용과 같이 thread는 stack 이외의 나머지 segment를 전부 공유하기 때문에, 

기존에 모든 section을 공유하지 않고 복사해서 새로 사용하는 `fork` 콜과 달리 `copyuvm` 함수를 호출하지 않고 page table을 공유할 수 있도록 `thread_create`를 통해 생성된 thread들은 모두 `master_thread`의 `pgdir` 을 가지도록 하였습니다.

그리고, `fork` 콜과 달리 이번 과제에서 `thread_create` 함수에서 `start_routine` 에 전달할 argument가 1개이므로, argument를 전달하는 `ustack` 의 크기는 2로 설정하였습니다.

그리고 `PGROUNDUP` 과 `allocuvm` 을 통해 `nt→master→sz` 위에 계속 stack을 쌓아서 각 thread들이 사용할 stack이 중첩되지 않고 독립적으로 사용될 수 있도록 하였습니다.

코드의 진행에 따라 순서를 명확히 확인할 수 있도록 주석에 자세한 설명을 추가하였습니다.

```c
ustack[0] = 0xffffffff;  // fake return PC
ustack[1] = (uint)arg;   // arg 주소 (start_routine의 argument로 사용) 
// 기존 exec와 달리 start_routine의 argument의 개수가 1개로 한정되어있으므로, 
// argc로 argument 포인터를 순회하지 않아도 됨

_sp -= 2 * sizeof(uint); // 위에서 설정한 ustack을 위한 공간 할당 (uint 자료형 2개 크기)

if(copyout(nt->master_thread->pgdir, _sp, ustack, 2 * sizeof(uint)) < 0){ 
  // 앞에서 ustack을 위해 공간을 할당해준 _sp에 ustack을 실제 메모리로 copy하여 할당
  nt->state = UNUSED; // 실패시 thread를 다시 UNUSED로 초기화해주고
  return -1; // -1 리턴
}

nt->tf->eip = (uint)start_routine; 
// forkret 이후 trapret에서 iret을 통해 이동할 새로운 thread의 시작 함수를 
// start_routine으로 설정
nt->tf->esp = _sp;  
// 새로운 thread가 가질 stack pointer를 _sp로 설정 
// (앞에서 할당한 user stack을 가리키는 stack pointer)

// 이후 또 다른 thread가 생성될 때 마다 기존의 메모리 위에 새로운 stack이 쌓이도록 하기 위해서 
// 같은 pid를 가지는 모든 process들의 sz를 앞에서 update한 sz를 가리키도록(공유하도록) 해줌 
acquire(&ptable.lock);
for(struct proc *p = ptable.proc; p < &ptable.proc[NPROC]; p++){
  if(p->pid == nt->pid){
    p->sz = nt->master_thread->sz; 
    // new thread의 sz도 여기서 한꺼번에 update하기 위해
    // nt->sz가 아닌 nt->master_thread->sz 이용
  }
}
release(&ptable.lock);

for(int i = 0; i < NOFILE; i++)
  if(nt->master_thread->ofile[i])
    nt->ofile[i] = filedup(nt->master_thread->ofile[i]); 
    // master_thread의 파일 디스크립터를 복제하여 new thread에 저장
nt->cwd = idup(nt->master_thread->cwd); 
// master_thread의 현재 작업 디렉토리를 복제하여 new thread에 저장

safestrcpy(nt->name, nt->master_thread->name, sizeof(nt->master_thread->name)); 
// 디버깅을 위한 master_thread의 이름을 복사해서 저장

acquire(&ptable.lock);

nt->state = RUNNABLE; 
// 에러 없이 여기까지 왔다면 정상적으로 thread가 생성되었으므로 
// 이 thread도 기존 process들처럼 스케줄링이 될 수 있도록 RUNNABLE 상태로 전환

release(&ptable.lock);

return 0;
```

주석에 자세히 설명해두었기 때문에, 중요한 부분만 정리하면,

`ustack` 을 통해 `start_routine` 에서 사용할 argument를 설정하고, `ustack` 을 실제 메모리에 복사한 후 `thread_create` 로 호출한 thread가 해당 함수의 argument인 `start_routine` 에서 시작할 수 있도록 하였습니다.

그리고, thread가 생성될 때 마다, 앞에서 설명했듯이 thread들 사이의 stack 공간이 겹치거나 공유되지 않고 각자 사용할 수 있도록 `thread_create` 에서 할당하고 update한 thread의 `sz` 를 공유할 수 있도록 하였습니다.

이렇게 되면 새로운 thread가 생성되어도 기존 thread의 stack 위에 새로운 stack이 쌓이게 되고, `nt->tf->esp = _sp;` 를 통해 stack 마다 각자 `esp` 를 다르게 가지므로 thread들 사이에 stack이 공유되거나 겹칠 일이 없습니다.

### `growproc`

해당 `growproc` 함수는 `sbrk` 시스템 콜에서 호출되는 함수로, `sbrk` 는 `malloc` 을 통해 `heap` 영역에 동적 할당될 때 호출되는 시스템콜입니다.

`thread_test.c` 의 **Test 3** 에서 한 thread가 동적 할당을 받은 뒤 다른 thread들이 접근하는데 문제가 없게 하거나, 여러 thread들이 동시에 동적 할당이나 해제를 해도 메모리 영역이 겹치지 않도록 하기 위해 구현하였습니다.

```c
int
growproc(int n)
{
...
  // malloc() 호출시 thread 사이에 메모리 할당 공간이 겹치지 않고 
  // 계속 다음 메모리에 쌓일 수 있도록 하고, 
  // 같은 thread들 끼리는 할당된 메모리를 공유할 수 있도록 sz를 update 해줌
  acquire(&ptable.lock);
  for(struct proc *p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == curproc->pid){ 
    // process가 호출했을 수도 있기 때문에 
    // curproc->master_thread->pid가 아닌 curproc->pid와 비교
      p->sz = curproc->sz; // thread마다 update된 sz를 공유
    }
  }
  release(&ptable.lock);

  switchuvm(curproc);
  return 0;
}
```

해당 구현이 없으면 `panic : remap` 오류가 발생하여 구현하였지만, `proc.h` 파일의 가장 아래 주석에서 확인할 수 있듯이 `xv6` 는 **text - data - stack - heap** 순서대로 메모리가 쌓여서 `sz` 뒤에 새로 heap 공간이 할당됩니다.

그래서, 이에 맞춰서 `thread_create` 에서 처럼 각 thread가 update 한 `sz` 를 공유하도록 하여 `heap` 이 같은 공간에 겹치는 문제는 해결하였고 Test 3는 통과하였지만, thread의 의미와 상충하는 부분이 있어 이를 **Trouble shooting** 파트에서 조금 더 자세히 말씀드리도록 하겠습니다.

### `thread_exit`

해당 함수는 기존 `exit` 함수를 참고하였고, thread가 종료되어 `ZOMBIE` 가 될 때, `retval` 만 update 하는 코드를 1줄만 추가하였습니다.

```c
// 기존 exit() 콜에서 struct proc에 추가한 retval만 업데이트 하는 코드만 추가하였습니다.
void
thread_exit(void *retval)
{
  struct proc *curproc = myproc();
  struct proc *p;
  int fd;

  if(curproc == initproc)
    panic("init exiting");

  // Close all open files.
  for(fd = 0; fd < NOFILE; fd++){
    if(curproc->ofile[fd]){
      fileclose(curproc->ofile[fd]);
      curproc->ofile[fd] = 0;
    }
  }

  begin_op();
  iput(curproc->cwd);
  end_op();
  curproc->cwd = 0;

  acquire(&ptable.lock);

  // Parent might be sleeping in wait().
  wakeup1(curproc->parent);

  // Pass abandoned children to init.
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->parent == curproc){
      p->parent = initproc;
      if(p->state == ZOMBIE)
        wakeup1(initproc);
    }
  }
  
  // ** 추가 부분 **
  curproc->retval = retval; // ZOMBIE로 바꾸기 전 retval을 update 해줌

  // Jump into the scheduler, never to return.
  curproc->state = ZOMBIE;
  sched();
  panic("zombie exit");
}
```

```c
// ** 추가 부분 **
  curproc->retval = retval; // ZOMBIE로 바꾸기 전 retval을 update 해줌
```

이외의 모든 코드는 `exit` 함수에서 수정할 필요가 없다고 생각되어 그대로 가져왔습니다.

### `thread_join`

해당 함수 또한 기존 `wait` 함수를 참고하였고, 기존 함수에서 수정한 부분은, `struct proc` 에서 추가한 thread 변수를 초기화하는 것과, argument로 받아온 `retval` 의 값을 update하는 것, 그리고 argument인 `thread` (=`tid`) 와 같은 thread를 정리하는 부분만 수정하였습니다.

```c
// 기존 wait() 콜에서 struct proc에 추가한 thread 관련 변수들을 초기화하고 
// thread_exit에서 update한 retval을 리턴하는 코드만 추가하였습니다.
int 
thread_join(thread_t thread, void **retval)
{
  struct proc *p;
  int is_find; 
  // process와 달리 tid로 찾는 경우이기 때문에 havekids대신 is_find로 변수 이름을 설정
  struct proc *curproc = myproc();
  
  acquire(&ptable.lock);
  for(;;){
    is_find = 0;
    // Scan through table looking for exited children.
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->tid != thread)
        continue;
      is_find = 1; // tid와 같은 thread를 찾은 경우
      if(p->state == ZOMBIE){
        // Found one.
        kfree(p->kstack);
        p->kstack = 0;
        // freevm(p->pgdir); 
        // thread는 각자 page table을 가지는게 아니라 복사하기 때문에 
        // process와 달리 여기서 page table을 free해주면 안됨 
        // page table은 master_thread(=process)가 종료될 때, 
        // 기존에 process가 종료되는 루틴에 따라 wait() 콜에서 회수될 것임
        p->pid = 0;
        p->parent = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;
        // struct proc에 추가한 thread 관련 변수들 초기화 후 
        // thread_exit에서 update한 retval을 받아와서 리턴
        p->is_thread = 0;
        p->tid = 0;
        p->master_thread = 0;
        *retval = p->retval;
        p->retval = 0;
        release(&ptable.lock);
        return 0;
      }
    }
    // process와 달리 tid로 찾는 경우이기 때문에 havekids대신 is_find로 변수 이름을 설정하였고, 
    // thread(=tid)를 찾지 못한 경우 is_find = 0 이므로 -1을 리턴
    if(!is_find || curproc->killed){
      release(&ptable.lock);
      return -1;
    }
    // Wait for children to exit.  (See wakeup1 call in proc_exit.)
    sleep(curproc, &ptable.lock);  //DOC: wait-sleep
  }
}
```

주석에서 상세히 설명한 것과 같이 해당 함수에서 중요한 부분은, 

기존 `wait` 함수에서는 `freevm(p->pgdir);` 을 통해 page table을 초기화해주는데, thread의 경우 master_thread를 비롯한 다른 thread 들과 page table을 공유하기 때문에 여기서 page table을 초기화하면 안되기 때문에 해당 코드는 사용하지 않도록 하였습니다.

### `exec`

```c
// exec()을 수행하면 master_thread(=process)와, 같은 master_thread를 가지는 
// 모든 thread들이 정리되어야 하므로, 호출한 process나 thread를 제외하고(curproc를 제외하고), 
// 같은 pid를 가지는 나머지 process와 thread를 종료하는 함수 추가 
// (ptable을 사용하므로 사용하기 편하도록 proc.c에 해당 함수 정의)
int
exec(char *path, char **argv)
{
  ...
  
  if(curproc->is_thread == 1){ 
  // curproc가 thread인 경우 
  // master_thread(=process)를 정리하면서 parent가 0이 되버리기 때문에,
    curproc->parent = curproc->master_thread->parent; 
    // 여기서 master_thread의 parent를 미리 저장
    // exec() 이후 exit()가 호출되면 
    // curproc->parent = curproc->master_thread->parent; 가 한번 더 호출되어
    // 이렇게 되면 이미 exec()에서 master_thread(=thread)의 
    // parent(=shell process)를 이미 할당했는데, 
    // 다시 한번 더 존재하지 않는 parent가 할당되서 오류가 발생하기 때문에
    // 이를 막기 위해 is_thread = 0으로 초기화하여 exit()에서 한번 더 
    // 한번 더 curproc->parent를 update하지 못하게 함
    curproc->is_thread = 0; 
  }

  kill_all_threads_without_curproc(curproc); 
  // exec()에서 실행할 curproc를 제외하고 master_thread(=process)와, 
  // 같은 master_thread를 가지는 모든 thread 정리
  ...
```

thread가 해당 함수를 수행하면, 해당 thread의 master_thread를 비롯한 같은 master_thread를 가지는 thread들이 모두 정리 되어야 하고 그 중 하나의 thread가 `exec` 함수를 수행해야 합니다.

과제 명세에는 해당 thread와 master_thread를 공유하는 모든 thread만 정리하면 된다는 정보만 적혀있지만, 만약 master_thread(처음 thread를 생성한 **process**)도 정리하지 않는다면, `thread_exec.c` 테스트에서 `curproc` 와 master_thread(=process)가 함께 실행되게 되어 master_thread의 실행으로 인해 xv6가 재부팅되는 현상이 발생하여 master_thread(=process)도 함께 정리해주었습니다.

그래서 master_thread를 비롯한 모든 thread를 정리하는 함수인 `kill_all_threads_without_curproc` 를 `proc.c`에 추가하였고,

`curproc` 만 남기고 나머지 thread를 전부 정리하도록 하였습니다.

그런데 `thread_exec` 에서 계속 `panic : trap` 이 발생하여 이를 

주석에서 설명해둔 것처럼 `parent` 를 다시 mapping 하여 해결하였습니다.

이에 대한 더욱 자세한 내용은 **Trouble shooting** 파트에서 설명하도록 하겠습니다.

### `kill_all_threads_without_curproc`

```c
// exec()와 exit()에서 master_thread(=process)와, 
// 같은 master_thread를 가지는 나머지 thread를 모두 종료해야 하므로 추가로 정의한 함수
void 
kill_all_threads_without_curproc(struct proc *curproc)
{
  struct proc *p;

  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == curproc->pid && p != curproc){ 
      // curproc의 경우 exec()에서 실행할 대상이기 때문에 
      // 여기서 찾은 p가 curproc인 경우는 제외해줘야함
      // 만약 바로 아래에서처럼 실행할 대상의 kernel stack을 free하면 trap 오류가 발생
      kfree(p->kstack);
      p->kstack = 0;
      // freevm(p->pgdir); 
      // thread는 각자 page table을 가지는게 아니라 복사하기 때문에 
      // process와 달리 page table을 free해주면 안됨 
      // page table은 master_thread(=process)가 exit()될 때 
      // 기존 wait() 콜에서 회수될거임
      p->pid = 0;
      p->parent = 0;
      p->name[0] = 0;
      p->killed = 0;
      p->state = UNUSED;
      // struct proc에 추가한 thread 관련 변수들 초기화
      p->is_thread = 0;
      p->tid = 0;
      p->master_thread = 0;
      p->retval = 0;
    }
  }
  release(&ptable.lock);
}
```

`exec` 와 `exit` 에서 master_thread와 나머지 thread를 정리하기 위한 함수입니다.

앞에서 설명한 것과 같이 `curproc` 를 남겨두기로 결정하였기 때문에, 

`if(p->pid == curproc->pid && p != curproc)` 에서 찾은 `p` 가 `curproc` 가 아닐 때만 thread를 정리하도록 하였습니다.

`thread_join` 함수와 거의 비슷한 내용이며 중요한 부분은 주석에 상세히 설명해두었습니다.

그리고 master_thread(=process)도 여기서 정리되지만, process 임에도 불구하고 `freevm(p->pgdir);` 를 해주지 않는 이유는 `curproc` 에게 master_thread의 parent를 mapping 해주었기 때문에, `curproc` 에서 `wait` 함수를 통해 page table을 정리하게 되기 때문입니다.

### `exit`

```c
void
exit(void)
{
	...
  if(curproc->is_thread == 1){ 
  // curproc가 thread인 경우 
  // master_thread(=process)를 정리하면서 parent가 0이 되버리기 때문에,
    curproc->parent = curproc->master_thread->parent; 
    // 여기서 master_thread의 parent를 미리 저장
    // curproc->is_thread = 0; 
    // exit() 이후 같은 process나 thread의 exec()이 일어나는 경우는 없을 것이므로 
    // 안해줘도 된다고 생각하지만, 정확하지 않아서 일단 exec()에서 처럼 작성
  }

  kill_all_threads_without_curproc(curproc); 
  // curproc를 제외하고 master_thread(=process)와, 
  // 같은 master_thread를 가지는 모든 thread 정리
	...
```

thread가 `exit` 을 호출시 `exec` 을 호출했을 때와 정확히 똑같이 master_thread와, 같은 master_thread를 가지는 thread를 전부 정리해야 하기 때문에 `exec` 함수에서 추가한 부분과 완전히 동일하게 코드를 추가하였습니다.

`curproc` 의 `parent` 를 mapping 하는 부분도 `exec` 와 거의 동일하기 때문에 **Trouble shooting** 파트에서 더 자세히 설명하도록 하겠습니다.

## 3. System call 구현

### `sysproc.c`

```c
int
sys_thread_create(void)
{
  thread_t *thread;
  void *(*start_routine)(void *);
  void *arg;

  if(argptr(0, (void *)&thread, sizeof(thread)) < 0 || argptr(1, (void *)&start_routine, sizeof(start_routine)) < 0 || argptr(2, (void *)&arg, sizeof(arg)) < 0){
    return -1;
  }

  return thread_create(thread, start_routine, arg);
}

int
sys_thread_exit(void)
{
  void *retval;

  if(argptr(0, (void*)&retval, sizeof(retval)) < 0){
    return -1;
  }

  thread_exit(retval);
  return 0;
}

int
sys_thread_join(void)
{
  thread_t thread;
  void **retval;

  if(argint(0, &thread) < 0 || argptr(1, (void*)&retval, sizeof(retval)) < 0){
    return -1;
  }

  return thread_join(thread, retval);
}
```

thread test에서 `thread_create`, `thread_exit`, `thread_join` 을 사용하기 위한 system call을 구현하였습니다. `argptr` 과 `argint` 를 통해 argument를 받아서 `proc.c` 에서 정의한 각 함수들에 argument를 넘겨서 수행하고 성공시 0, 실패시 -1을 return하도록 하였습니다.

아래는 이전 Project와 같이 system call을 등록하는 코드를 담고 있는 파일들의 내용입니다.

### `syscall.c`

```c
...
extern int sys_thread_create(void);
extern int sys_thread_exit(void);
extern int sys_thread_join(void);

static int (*syscalls[])(void) = {
...
[SYS_thread_create] sys_thread_create,
[SYS_thread_exit]   sys_thread_exit,
[SYS_thread_join]   sys_thread_join,
};
```

### `syscall.h`

```c
...
#define SYS_thread_create 22
#define SYS_thread_exit   23
#define SYS_thread_join   24
```

### `usys.S`

```c
...
SYSCALL(thread_create)
SYSCALL(thread_exit)
SYSCALL(thread_join)
```

## 4. 선언 및 Makefile

### `user.h`

```cpp
// system calls
int fork(void);
...
int thread_create(thread_t *thread, void *(*start_routine)(void *), void *arg);
void thread_exit(void *retval);
int thread_join(thread_t thread, void **retval);
```

thread test 프로그램에서 등록한 system call을 사용할 수 있도록 `user.h` 에 시스템 콜들을 선언하였습니다.

### `defs.h`

```cpp
// proc.c
int             cpuid(void);
...
int             thread_create(thread_t *thread, void *(*start_routine)(void *), void *arg);
void            thread_exit(void *retval);
int             thread_join(thread_t thread, void **retval);
void            kill_all_threads_without_curproc(struct proc*);
```

정의한 `thread_create`, `thread_exit`, `thread_join`, `kill_all_threads_without_curproc` 함수를 선언하였습니다.

### `Makefile`

```makefile
...
UPROGS=\
	_cat\
	...
	_thread_test\
	_thread_exec\
	_thread_exit\
	_thread_kill\
	_hello_thread\
...

EXTRA=\
	mkfs.c ulib.c user.h cat.c echo.c forktest.c grep.c kill.c\
	...
	printf.c umalloc.c thread_test.c thread_exec.c\ 
	thread_exit.c thread_kill.c hello_thread.c\
	...
```

(pdf에서 길이가 잘려서 `EXTRA=\` 부분을 wiki에서만 2줄로 나눴습니다.)

thread test를 위한 `thread_test`, `thread_exec`, `thread_exit`, `thread_kill`, `hello_thread` 프로그램을 빌드할 수 있도록 추가하였습니다.

# Result

`xv6-public` 폴더 내에서 `make` → `make fs.img` → `./bootxv6.sh` 순서대로 실행하면 xv6 실행이 가능합니다.

## `thread_test.c` - Test 1

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/7a802305-f24c-4f0a-bb11-e9fe4c108e0e/Untitled.png)

명세의 결과와 같이 thread 0은 곧바로 종료하고 thread 1이 2초 뒤 종료되면 바로 main thread에서 join이 종료되어 Test 1이 정상적으로 passed 되는 것을 확인할 수 있습니다.

## `thread_test.c` - Test 2

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/14296381-cc43-42b2-8398-fc3884818d6d/Untitled.png)

Test 2도 마찬가지로 명세의 결과와 같이 fork가 일어나면 자식  프로세스와 부모  프로세스가 주소 공간을 공유하지 않고 정상적으로 fork가 일어나서 Test 2가 passed 되는 것을 확인할 수 있습니다.

## `thread_test.c` - Test 3

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/9d133296-e01a-44f2-957d-a69ec5dbea15/Untitled.png)

Test 3도 명세의 결과와 같이 한 sbrk가 정상적으로 동작하여  각 스레드들이 동적 할당 받은 메모리 공간이 겹치지 않고, 다른 스레드들이 접근하는 데에 문제가 없기 때문에 Test 3가 정상적으로 passed 되는 것을 확인할 수 있습니다.

## `thread_exec.c`

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/f2d6d737-3994-4180-aa60-9d658ad4757f/Untitled.png)

명세와 같이 thread에서 `exec` 을 호출 시 한 thread 이외의 master_thread를 포함한 다른 thread들이 모두 종료되어 정상적으로 Hello, thread! 를 출력하고 종료되는 것을 확인할 수 있습니다.

## `thread_exit.c`

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/0b631626-3274-4eec-992c-603cc45ea5af/Untitled.png)

명세와 같이 thread에서 `exit` 를 호출하면 해당 프로세스 내의 모든 thread가 종료되어 Exiting… 이후 바로 정상적으로 쉘로 빠져나가서 종료되는 것을 확인할 수 있습니다.

## `thread_kill.c`

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/c4fdee41-e3f8-4278-97d1-f1206d090b74/Untitled.png)

명세와 같이 프로세스가 kill 되었을 때, 해당 프로세스 내의 모든 스레드가 올바르게 종료되고, 부모 프로세스의 thread는 자식 thread에 영향을 받지 않는 것을 확인할 수 있습니다.

# Trouble shooting

## 1. `exec`, `exit` 에서 `parent` 관리

**Implement** 파트에서도 설명했듯이, `exec` 와 `exit` 에서 해당 함수를 호출한 `curproc` 이외에 master_thread와, 같은 master_thread를 가지는 모든 thread가 종료되어야 합니다.

그렇기 때문에 `kill_all_threads_without_curproc` 함수를 구현하여 `curproc` 를 제외하고 master_thread를 비롯한 모든 내부 thread를 종료하였습니다.

그런데 여기서 처음에는 `kill_all_threads_without_curproc` 만 호출해주면 모든 thread가 정리되고 `curproc` 는 `exit` 에서 종료될 것이라고 예상했는데, 아래와 같이 `thread_exec` 과 `thread_exit` 에서 종료가 되지 않아 쉘로 빠져나가지 못하는 상황이 발생하였습니다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/33177873-6686-49d3-b387-0c5301435d90/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/5d447886-cdcc-4de7-9f26-6e21dd44e059/Untitled.png)

여기서 뭔가 `curproc` 들이 제대로 종료가 되지 못하는 이유가 해당 `curproc` 를 종료시켜 줄 `parent` 가 존재하지 않아서 그럴 것 같다는 예상으로 `kill_all_threads_without_curproc` 를 수행한 이후 `curproc->parent` 가 어떻게 변하는지 확인하기 위해 `exit` 과 `exec`함수에서 디버깅을 위해 아래의 코드를 추가하였습니다.

```
kill_all_threads_without_curproc(curproc); 
// curproc를 제외하고 master_thread(=process)와, 
// 같은 master_thread를 가지는 모든 thread 정리
cprintf("parent pid is : %d\n\n", curproc->parent->pid); // 추가했던 부분
```

결과적으로 아래와 같이 `curproc->parent->pid` 가 0으로 존재하지 않는 `parent` 가 설정되었다는 것을 알 수 있었고, 이는 `kill_all_threads_without_curproc` 에서 thread의 master_thread의 `parent` 와 `pid` 를 0으로 초기화 하는 과정에서 `curproc→parent->pid` 도 0으로 초기화 되었기 때문이라는 것을 알 수 있었습니다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/b1ecce69-9867-4740-977d-8a1b452f31a9/Untitled.png)

따라서, 아래와 같이, 이를 해결하기 위해 `exec` 함수와 `exit` 함수에서 `kill_all_threads_without_curproc` 앞에 미리 master_thread의 parent가 0으로 초기화 되기 이전에 `curproc->parent` 를 master_thread의 `parent` 를 가리키도록 추가해두었습니다.

```c
if(curproc->is_thread == 1){ 
  curproc->parent = curproc->master_thread->parent; 
  // 여기서 master_thread의 parent를 미리 저장
}
```

하지만 이렇게 하면 `thread_exit` 는 정상적으로 동작하지만 `thread_exec` 에서 다시 아래와 같이 `curproc` 의 `parent` 가 존재하지 않는 문제가 발생하였습니다.

(`kill_all_threads_without_curproc` 바로 위에 `tid` 를 디버깅 프린트를 추가하였습니다.)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/5b8ce9ec-61b3-4929-a8c6-65dd195e46ff/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/eca98494-15a7-4d3c-af54-e7d4dc6a74d4/Untitled.png)

해당 문제에서 오래 시간이 걸렸지만, `thread_exit` 와 `thread_exec` 의 차이를 분석해본 결과 `thread_exit` 은 thread(`tid = 1`)가 **exit** 으로 바로 종료되지만, `thread_exec` 은 thread(`tid = 6`)가 **exec → exit** 순서로 종료된다는 것을 알 수 있었습니다. 

여기서, `thread_exec` 는 `exec` 에서 master_thread를 정리하는 `kill_all_threads_without_curproc` 를 호출하기 전에 master_thread의 parent를 통해 `curproc->parent` 를 이미 update했지만, `exit` 에서 다시 이미 종료되어 버린 master_thread의 parent를 다시 update하기 때문에, 문제가 발생한다는 것을 깨닫게 되었습니다.

따라서, 아래와 같이 `exec` 에서 thread의 경우 master_thread를 정리하기 전에 이미 `curproc->parent` 를 update 했다면, 다시 `exit` 에서 이미 정리된 master_thread로 update하지 않기 위해 `curproc->is_thread = 0;` 으로 바꾸어서 `exit` 에서는 `curproc->parent` 를 update 하지 않도록 구현하였고, 결과적으로 테스트를 성공적으로 통과할 수 있었습니다.

추가로 `exit` 내부에서도 `curproc->is_thread = 0;` 를 추가하였는데, 제 생각에는 `exit` 로 종료된 이후 같은 thread에서 다시 `exec` 을 호출하는 경우에 대해서 없을 것이라고 예상하지만, 제가 혹시라도 놓친 예외 상황이 존재할지도 모른다는 생각에 일단은 `curproc→is_thread = 0;` 코드를 작성한 후 주석처리해두었습니다.

`exit` 에서는 해당 코드를 주석처리 해두더라도 test 파일에 대해서는 정상적으로 동작합니다.

```c
if(curproc->is_thread == 1){ 
// curproc가 thread인 경우 master_thread(=process)를 정리하면서 parent가 0이 되버리기 때문에,
  curproc->parent = curproc->master_thread->parent; 
  // 여기서 master_thread의 parent를 미리 저장
  // exec() 이후 exit()가 호출되면 
  // curproc->parent = curproc->master_thread->parent; 가 한번 더 호출되어
  // 이렇게 되면 이미 exec()에서 master_thread(=thread)의 parent(=shell process)를 
  // 이미 할당했는데, 다시 한번 더 존재하지 않는 parent가 할당되서 오류가 발생하기 때문에
  // 이를 막기 위해 is_thread = 0으로 초기화하여 exit()에서 
  // 한번 더 curproc->parent를 update하지 못하게 함
  curproc->is_thread = 0; 
}
```

해당 과정에서 쓴 시간이 매우 길고 해당 과정을 통해 thread를 비롯한 `exec` 와 `exit` 콜에 대해 더욱 더 자세히 이해할 수 있어서 해당 파트에서 작성하였습니다.

## 2. heap 구조

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/45ef04a0-81fe-403f-bad6-97af3f45becd/Untitled.png)

lab에서 배운 자료와 같이 thread들은 **text, data, heap** section을 공유하고 **stack** 섹션을 각자 가지게 됩니다.

그렇기 때문에, 사실 처음 thread_test를 진행할 때는 `thread_create` 함수에서 thread 간에 page table을 공유할 수 있게 해주었기 때문에, **heap** section 또한 공유될 수 있을 것이라고 생각했는데, 

과제의 명세에서도 나와있듯이 `sbrk` 를 thread에서도 동작할 수 있도록 수정하지 않으면 아래와 같이, 

`panic : remap` 오류가 발생합니다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/edf3adca-95f8-4e45-9113-b822439c3958/Untitled.png)

`panic : remap` 오류에 대해 찾아본 결과 이미 매핑되어서 사용중인 page table에 다시 새로운 page table을 mapping 할 때 발생하는 오류라는 것을 알 수 있었고, `malloc` 을 호출시 `sbrk` 시스템 콜을 호출하고, `sbrk` 시스템 콜은 `proc.c` 의 `growproc` 를 호출하여 새로운 **heap** 영역의 공간을 할당한다는 것을 알 수 있었습니다.

그래서 기존 `growproc` 를 보면, 아래에서 처럼 `sz` 위에 argument로 받은 `n` 크기의 새로운 메모리 공간을 할당하는데 thread들은 page table을 공유하기 때문에, 여기서 update한 `sz` 를 공유하지 않는다면, 한 thread가 동적 할당하고 나서 update한 `sz` 를 다른 thread에서 update할 수 없어서 이미 할당된 공간에 다시 동적 할당을 진행하게 되어서 `panic : remap` 오류가 발생한다는 것을 알 수 있었습니다.

```c
int
growproc(int n)
{
  uint sz;
  struct proc *curproc = myproc();

  sz = curproc->sz;
  if(n > 0){
    if((sz = allocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  } else if(n < 0){
    if((sz = deallocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  }
  curproc->sz = sz;
```

그리고 `thread_create` 함수를 작성할 때도, `sz` 를 update하지 않았을 때 같은 오류가 발생했어서 원인과 분석을 비교적 빠르게 할 수 있었습니다. 그래서 `thread_create` 에서 처럼 동적 할당 후 update 된 `sz` 를 공유하여 `sz` 위에 계속 heap 공간이 쌓일 수 있도록 아래와 같이 구현하였습니다.

```c
// malloc() 호출시 thread 사이에 메모리 할당 공간이 겹치지 않고 계속 다음 메모리에 쌓일 수 있도록 하고, 
// 같은 thread들 끼리는 할당된 메모리를 공유할 수 있도록 sz를 update 해줌
acquire(&ptable.lock);
for(struct proc *p = ptable.proc; p < &ptable.proc[NPROC]; p++){
  if(p->pid == curproc->pid){ // process가 호출했을 수도 있기 때문에 curproc->master_thread->pid가 아닌 curproc->pid와 비교
    p->sz = curproc->sz; // thread마다 update된 sz를 공유
  }
}
release(&ptable.lock);
```

그런데 사실 해당 코드를 작성한 결과로 thread들 사이에 update된 `sz` 를 공유하여 `heap` 영역의 동적 할당이 겹치지 않게 되어 Test 3는 정상적으로 통과했지만 의문이 든 점이 있습니다.

수업시간에 배운 logical address space는 낮은 주소부터 차례대로 **text → data → heap → stack** 영역이 쌓이게 되고 각 section은 연속적이라고 알고 있는데, 위처럼 구현하면 **text** 와 **data** 섹션은 page table을 통해 공유되지만, `sz`를 update하며 `sz`위에 새로운 thread의 **stack**과 **heap** 영역이 쌓이기 때문에,

 **stack** → **stack** → **heap** → **heap** → **stack** 같은 순서로 `sz` 가 update 되어 연속적이지 않은 logical memory space가 만들어질 수 있다는 것을 알 수 있었습니다.

이렇게 되면 **heap** 영역이 thread 들 사이에서 겹치지 않도록 할당된다는 것은 보장되지만, 어떻게 이 영역들이 thread들 사이에서 **stack**에 영향을 받지 않고 공유될 수 있는지에 대해서 의문이 들었었습니다.

xv6의 page table과 메모리 구조, 그리고 paging에 대해 더욱 더 깊은 공부가 필요하다는 것을 깨달았고, paging 기법과 page table에 대해 다시 생각해보고, 구글링을 통해 xv6의 `sbrk` 에 대해 찾아보며 아래와 같은 그림을 찾아볼 수 있었습니다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/3831ffa2-9bf2-456b-b924-d1495111aede/Untitled.png)

해당 그림에서 `sbrk`를 호출하면 **stack**위에 **heap** 영역이 쌓인다는 것을 알 수 있었고, thread 간에 page table을 공유하기 때문에, **text, data** 섹션이 공유되는 것처럼 **heap** 영역도 logcial address space에서는 연속적이지 않을 수 있지만 page table이 mapping해주는 address에 따라 **text, data** 섹션처럼 여러 thread 들 사이에서 공유될 수 있을 것이라는 결론을 내릴 수 있었습니다.

그리고 **stack**은 이와 다르게 page table을 공유하더라도 `esp`를 통해 접근하기 때문에, 

`thread_create` 에서 각 thread의 `esp` 에 할당된 stack 주소를 통해 **stack**에 접근할 수 있기 때문에, 각 thread가 공유할 수 없고 독립적으로 사용할 수 있다는 결론을 내릴 수 있었습니다.

# Locking Wiki

thread의 locking을 구현하기 위해서 수업 시간에 배운 내용을 적용하여 semarphore를 선언하고, 

해당 semarphore를 atomic하게 접근하여 locking을 구현하려는 계획을 세워서 `pthread_lock_lunux.c` 를 수정하려고 하였습니다.

하지만, 결국 semarphore 변수에 atomic하게 접근하는 구현을 성공하지 못하여 C library의 `stdatomic.h` 에 구현되어 있는 `atomic_int` 자료형을 통해 구현을 하였습니다.  

```c
#include <stdio.h>
#include <pthread.h>
#include <stdatomic.h>

int shared_resource = 0;

#define NUM_ITERS 100000
#define NUM_THREADS 10000

typedef atomic_int semarphore;
// typedef int semarphore;

semarphore s = 1;

void lock(semarphore *s);
void unlock(semarphore *s);

void lock(semarphore *s)
{
    while(*s <= 0);
    (*s)--;
}

void unlock(semarphore *s)
{
    (*s)++;
}
```

`NUM_ITERS` 와 `NUM_THREADS` 의 크기를 각각 10의 지수배로 증가하면서 테스트를 해보았을 때, 100000과 10000까지 정상적으로 `shared_resource`가 출력되는 것을 확인했고, 더이상 키우면 출력이 진행되지 않았습니다. (사실 `atomic_int` 대신 주석친 `int` 로 `semarphore` 를 선언해주어도 100000과 10000으로 설정한 상황에서는 정상적으로 출력이 되는 것을 확인할 수 있었습니다.)

먼저, C library를 통해 구현하여 과제의 요건과는 일치하지 않지만, 제가 구현한 내용에 대해서 간단히 설명드리자면 `semarphore` 변수를 **atomic**하게 선언하여, 여러 thread가 동시에 `semarphore` 변수에 접근하는 것을 막아주었습니다.

그리고 가장 먼저 `semarphore` 를 1로 초기화 한 후 `lock`에서는 `semarphore` 를 argument로 넘겨서 가장 먼저 들어온 thread는 `*s <= 0` 조건에 걸리지 않게 되어, lock을 빠져나올 수 있게 되고, 다른 변수들이 critical section인 `shared_resource`에 접근하지 못하도록 `(*s)--;`* 를 해줍니다. 그리고 shared_resource에 접근이 끝나면 `unlock` 을 통해 다음 thread가 critical section에 들어올 수 있도록 `(s)++;` 을 해주어 semarphore에 대한 lock을 풀어주었습니다.

하지만, 이 구현에는 C library의 `atomic_int` 자료형을 사용하였기 때문에 완전하게 구현한 것이라고 할 수 없습니다. 그래서 locking을 개선하기 위한 방법에 대해 서술하고 wiki를 마치도록 하겠습니다.

1. `atomic_int` 대신 `semarphore` 에 피터슨 알고리즘을 적용하여, atomic하게 만들어줘야 합니다. 제일 처음 이 방법으로 구현하려고 하였지만, process나 thread가 3개 이상일 때, 피터슨 알고리즘에서 `turn` 을 설정하는 것에 대한 아이디어를 찾지 못하여 구현하지 못하였습니다.

1. **busy waiting** 대신 **block/wakeup** 방식으로 semarphore를 구현할 수 있도록 하면 critical section의 길이가 길고 process 수가 많을 때 더욱 효과적일 수 있습니다.