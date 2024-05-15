# 1. Introduction

이번 **Project 02** 에서는 운영체제의 스케줄링을 이해하기 위해, 

xv6에서 기본적으로 사용하고 있는 **Round-Robin** 방식의 스케줄러를 수정하여,

**4-MLFQ(4-Multi-Level-Feedback-Queue)**와 **Moq(Monopoly-Queue)**를 구현하는 것을 목표로 합니다.

우리가 구현해야 할 **MLFQ**와 **Moq**에 대한 설명은 *Design* 파트에서 이어가도록 하고, 

이를 구현하기 위해 먼저 xv6의 기존 **Round-Robin** 방식의 스케줄러의 동작을 이해하며 간단한 구현 계획을 세워보도록 하겠습니다.

## 1. xv6의 기본 스케줄링 과정 (Round-Robin)

1. **1 ticks** 를 주기로 **timer interrupt** 가 발생 
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/17bf4df3-f494-4f69-9004-a8b7e9909e1a/Untitled.png)
    
2. **timer interrupt** 가 발생한 경우 아래의 `trap.c` 파일에서 `tf->trapno` 의 값을 `switch` 문으로 확인하여 `tf->trapno == T_IRQ0 + IRQ_TIMER` 에서 타이머 인터럽트를 처리
3. 해당 `case` 에서는 아래의 코드와 같이 `ticks` 값을 +1 해준 후 `lapiceoi()` 함수를 통해 interrupt 처리가 끝났음을 cpu에게 알림
4. 이후 `break;` 를 통해 `case` 를 빠져나간 이후 109번 코드로 이동하여 현재 process가 `RUNNING` 상태인 경우 스케줄링에 의해 자신의 cpu 사용을 넘겨주기 위해 `yield()` 함수를 호출
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/13deca45-75cd-4555-87be-420ac834401c/Untitled.png)
    

1. `yield()` 함수에서는 아래와 같이 현재 프로세스를 `RUNNABLE` 상태로 변경하고 `proc.c` 파일의`sched()` 함수를 호출

2. `proc.c`의 `sched()` 함수에서는 `swtch(&p->context, mycpu->scheduler)` 콜을 호출하여 현재 프로세스(`p→context`)의 **kernel stack**에서 `scheduler` 의 **kernel stack**로 이동 

(`scheduler` 프로세스를 통해, 다음으로 스케줄링 할 새로운 `process` 를 선택하여 `context switch` 을 하기 위해)

(`swtch()` 의 `param1 = old process`, `arg1 = new process` )

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/6dca29e1-e91f-48e7-ba27-3069515883fc/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/f23c4c7c-2b89-4edf-8783-fdb8267d5f4b/Untitled.png)

1. `sched()` 함수의 첫번째 `swtch(&p->context, mycpu()->scheduler)` 를 통해, 
현재 프로세스(`p->context`)의 **kstack** 에서 `context` 를 전부 가져와서 `scheduler`프로세스로**context switch**가 끝나면, (`swtch()` 함수의 수행 과정은 아래에서 추가 설명) 

    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/d5bd0245-abc1-47b4-9e3e-8e3c322156b0/Untitled.png)
    

1. `scheduler` 프로세스에서 `scheduler()` 함수를 수행하여 `for` 문을 통해 `p = ptable.proc` 에서 시작하여 전체 `ptable` 에서 가장 먼저 나온 `RUNNABLE` 상태인 프로세스를 찾아서 해당 프로세스를 `struct cpu *c` 에 `c->proc = p;` 로 저장하고,
 
해당 프로세스의 `state` 를 `RUNNING` 으로 변경한 후 다시 `swtch(&(c->scheduler), p->context)` 함수를 호출하여 `scheduler` 프로세스에서 찾은 `RUNNABLE` 한 프로세스인 `p` 의 프로세스로 **context switch** 수행 

`scheduler` 는 결국 **Round-Robin(RR)** 을 통해 `RUNNABLE` 상태의 프로세스를 찾기 위해
(= **스케줄링을 하기 위해**) 중간에 거쳐가는 프로세스라는 것을 알 수 있음

그렇다면 우리는 `scheduler` 함수를 수정하여 기존 RR 방식이 아닌, **MLFQ** 와 **Moq** 방식으로 스케줄링이 되도록 수정하면 될것임

## 2. `swtch(&p->context, mycpu()->scheduler)` 함수의 수행 과정

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/a2fc6644-30f4-4599-81e7-cf142ff32d67/Untitled.png)

1. `swtch(&p->context, mycpu->scheduler)` 의 과정을 살펴보면, 2개의 `arguments`를 가지는데, 이를 가장 먼저 **kernel stack**에 차례대로 저장함

(`param1 = old process`, `arg1 = new process` )

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/96d60dd8-48d9-4902-9fc9-c8e3fc8c9042/Untitled.png)

1. `swtch()` 함수를 `call` **instruction이 실행되면, calling convention에 의해,** 
`program counter(=%eip)` 와 2개의 `parameter` 를 **kernel stack**에 `push`함

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/4215d8d9-fa6a-4023-b6a3-60a37b8fce2e/Untitled.png)

1. `swtch.S` 파일에 저장된 `swtch()` 함수의 매크로처럼 `eax(->old)`와 `edx(->new)` 에 2개의 `argument` 를 차례대로 저장

    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/945becfa-56de-41b8-847d-6100a8ccf992/Untitled.png)
    

1. 이후 `struct context` 에 해당하는 레지스터 중, 이미 들어간 `eip` 를 제외한 `param1(=**old process)**`의 나머지 레지스터를 **현재 process**의 **kstack**에 전부 `push`

    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/44c392be-fa02-430d-b5f3-afbd27898c4b/Untitled.png)
    

1. 이후 `eax` 에는 **현재 process(`p→context`)의 old kstack**의 최상단을 가리키는 `esp` 를 저장하고, 
그 다음에 새로운 **new kstack** 을 가리키기 위해 `esp`를 **new kstack**을 가리키는 `edx` 값 대입해서 업데이트하고, 새로운 `mycpu()->scheduler` 프로세스의 **kstack**으로 이동

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/0af0f6c3-c138-40c0-8d9d-b611f8ba9cdf/Untitled.png)

1. `cpu->scheduler` 의 **kstack**이 이전에 (=위에서 했던 바로 이전이 아닌 `swtch(cpu->scheduler, x)` 를 통해서 저장했던) 저장되있었기 때문에, 
**11.** 을 통해 `cpu->scheduler` 의 **kstack**으로 이동했으니, 이동한 `scheduler` 의 **kstack**에 저장된 `context` 를, `pop` 을 통해 가져와서 현재`context`에 레지스터들을 저장

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/375da75d-596e-4ce2-91a2-abdf10677fa2/Untitled.png)

1. 새로운 **kstack**(`c→scheduler`)으로 이동해서 `pop` 을 통해 `context` 를 전부 꺼내와서 저장했다면, `ret` 을 통해 `eip` 에 저장된 `instruction` 으로 이동함
 
(`param1,2`는 이전에 `swtch(&(c->scheduler), x)` 콜을 하며 **이미 쓴 argument 이므로** 여기선 필요 없으므로 신경쓰지 않아도 됨)

**이제 새로운 `process` (=`c→scheduler`) 로 context switch가 완료되어 schedule을 하는 프로세스가 동작할 수 있음**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/1f2b552d-da96-4b11-8489-ae00d1e124c0/Untitled.png)

1. 이제 `scheduler` 프로세스로 `context`가 이동했기 때문에, `scheduler` 함수에서 찾은 `RUNNABLE`한 프로세스인 `p`를 argument로 한번 더, `swtch(&(c->scheduler), p->context)` 를 호출해주면 완전히 **다른 process로 context switch가 완료**되어 스케줄링이 끝나게 됨을 알 수 있음

# 2. Design

*Introduction* 파트에서 살펴보았듯이 xv6의 스케줄링 과정을 살펴보면 타이머 인터럽트 발생 시,

1. `trap.c` 에서 `timer interrupt` 처리
2. `yield()` 호출
3. `sched()` 호출
4. `swtch(&p->context, mycpu()->scheduler)` 호출
5. `scheduler()` 호출
6. `swtch(&(c->scheduler), p->context)` 호출

순서를 통해 새로운 프로세스로 스케줄링이 일어난다는 것을 알 수 있습니다.

그리고 `swtch.S` 에 정의된 매크로 함수를 통해 **kernel stack**에 알아서 context를 저장해주고, 
새로운 process로 실행흐름(`eip`)를 이동시켜 주기 때문에, **context switch**가 일어나는 과정 자체에는 큰 신경을 쓰지 않아도 된다는 것을 알 수 있습니다.

그렇다면, Project 02의 명세를 살펴보며 어떤 부분을 우리가 직접 수정하고 새로운 로직을 구현해야할지 알아보도록 하겠습니다.

1. 먼저, **MLFQ**는 L0 ~ L3 인 총 4개의 큐로 이루어져있고, 큐의 수가 작을수록 우선순위가 높은 큐이기 때문에, L0 부터 L3 순서대로 스케줄링을 진행해야한다는 것을 알 수 있습니다.

**여기서 우리는 프로세스를 담을 queue 구조체를 만들어야 겠다는 계획을 할 수 있습니다.

이는 `proc.h` 파일에 `struct proc_queue` 형태로 구현할 것입니다.**

2. 그리고 각 Li 큐는 **2i + 2**의 **time quantum**을 가지는데, 이는 기본적인 xv6에서는 1 ticks이 지나 timer interrupt가 발생할때 마다 RR에 의해 무조건 다른 process로 스케줄링을 진행하는 것과 달리,
각 프로세스가 위치하는 queue의 **time quantum을 전부 쓰지 않은 경우에는**, 
자신이 가장 높은 우선순위를 가진 queue에 존재하는 한 다른 프로세스로 스케줄링 되지 않고 계속 수행을 할 수 있다는 것을 의미합니다. 

**여기서 우리는 각 프로세스와 queue 마다 time quantum이 존재하기 때문에 이를 각 구조체에 변수로 추가해야 겠다는 것을 계획할 수 있습니다.

이는 `proc.h` 파일의 `struct proc` 와 `struct proc_queue` 에 변수로 추가할 것입니다. 
구분하기 위해 `struct proc` 에는 현재까지 얼마나 ticks를 수행했는지 `int run_ticks` 이름으로, `struct proc_queue` 에는 `int time_quantum` 으로 추가할 것입니다.**

3. 그리고 처음 실행된 프로세스는 모두 가장 높은 레벨의 큐인 L0에 들어갑니다.

**여기서 우리는 처음 프로세스를 실행하는 부분에서 해당 프로세스들은 모두 L0에 저장해야겠다는 것을 계획할 수 있습니다.

이는 `proc.c` 파일에서 ptable을 가장 먼저 init하는 `pinit()` 함수에 각 queue를 `init` 해주고, 새로 생성된 각 process를 alloc해주는 `allocproc()` 처음 생성된 프로세스들을 모두 L0에 `enqueue` 해줄 것입니다.**

1. L0, L1, L2 큐는 기본 RR 정책을 따르며 L0→L1→L2→L3 순서로 `RUNNABLE`한 프로세스를 스케줄링합니다. 
그리고 각 큐의 프로세스가 큐에 할당된 time quantum을 모두 사용했을 때, time quantum을 초기화하며, 해당 프로세스는 L0에서 pid가 홀수인 경우 L1로, 짝수인 경우 L2로 이동하며, L1, L2의 경우 L3로 이동합니다.

**여기서 우리는 스케줄링을 진행하는 `scheduler()` 함수에서 L0→L1→L2→L3 순서로 `RUNNABLE`한 프로세스가 있는지 찾고 해당 프로세스가 각 큐에 할당된 time quantum을 전부 사용했다면, 다음 큐로 이동시키고, 아니라면 해당 프로세스를 `RUNNING` 상태로 만들어 스케줄링 하겠다고 계획할 수 있습니다.

이는 `scheduler()` 함수에 L0→L1→L2→L3 순서로 if를 통해 `RUNNABLE`한 프로세스를 찾는 코드를 추가하고, 찾은 프로세스의 time quantum과 그 프로세스가 속한 큐에 할당된 time quantum을 비교하여, 조건을 만족하는 경우 time quantum을 초기화하고 프로세스를 이동시키느 코드를 추가할 것입니다.**

1. L3 큐에서는 priority 스케줄링을 합니다. 같은 큐 내에서 priority가 높은 프로세스가 먼저 스케줄링 되어야 하고, priority를 변경할 수 있는 `setpriority` 시스템 콜이 추가되어야 합니다.
그리고, priority는 0 이상 10 이하의 정수 값을 가지며 priority 값이 클수록 우선순위가 높고, 처음 프로세스가 실행될 때는 priority를 0으로 설정합니다.
그리고 L3 큐에서 실행한 프로세스가 time quantum을 모두 사용한 경우 해당 프로세스의 priority가 1 감소하며, time quantum은 초기화됩니다.

**여기서 우리는 priority 스케줄링을 하는 L3 큐를 위해 프로세스 구조체에 `priority` 라는 0 이상 10 이하의 `int` 타입의 변수를 추가하고, `setpriority` 시스템 콜을 구현해야 겠다는 것을 계획할 수 있습니다. 그리고 L0~L2에서처럼 time quantum을 비교하는 코드를 추가하고, priority를 감소시키고 time quantum을 초기화하는 코드를 추가해야겠다는 계획을 할 수 있습니다.

이는 `proc.h` 의 `struct proc` 에 `int priority` 변수를 추가하고 `proc.c` 의 `scheduler()` 함수에  time quantum을 비교하는 코드를 추가할 것입니다.
그리고 `proc.c` 파일에 `setpriority` 함수를 구현하고, 이의 wrapper 함수를 `sysproc.c` 파일에 `sys_setpriority` 시스템 콜을 통해 구현할 것입니다.**

1. Starvation을 막기 위해 **priority boosting**을 구현해야 하며, 해당 기능은 `Global ticks`이 100이 될 때마다 모든 프로세스들은 L0 큐로 재조정하고, 모든 프로세스들의 time quantum을 초기화하는 기능을 합니다.

**여기서 우리는 모든 프로세스들을 L0 큐로 재조정하고 time quantum을 0으로 초기화하는 함수인 `priorityboost` 함수를 `proc.c` 에 구현하고, `trap.c` 에서 `ticks` 변수가 100이 될 때마다 `ticks = 0;` 으로 수정하고 `priorityboost` 함수를 호출해야 겠다는 계획을 할 수 있습니다.**

1. Moq의 경우 **FCFS**을 따르는 queue입니다. 평소에는 스케줄링 되지 않다가 `monopolize` 시스템 콜이 호출되면 즉시 스케줄링 되며, `priorityboost`는 Moq를 스케줄링하는 동안에는 발생하지 않습니다.
Moq의 모든 프로세스들이 종료되면 자동으로 `unmonopolize` 시스템 콜이 호출되며, 이때, `Global ticks` 는 0으로 초기화되며 기존의 MLFQ로 돌아갑니다. 

**여기서 우리는 FCFS로 동작하는 Moq 를 구현하는 `monopolize` 시스템 콜과 `unmonopolize` 시스템 콜을 구현해야 겠다는 것을 계획할 수 있으며, 
Moq에서는 FCFS를 위해 queue의 `front`에 해당하는  프로세스부터 수행을 계속 할 수 있도록 해야합니다. 
그리고 앞에서 구현하기로 계획한 `priorityboost` 에 moq인 경우 아무 수행을 하지 않도록 하는 코드를 추가해야 합니다.**

**이는 `proc.c` 파일에 `int is_moq` 변수를 추가하여 `monopolize` 시스템 콜이 호출됬을 때, 
이 값을 `1` 로 수정하고 평소에는 `0` 을 가지도록 하여 `scheduler()` 함수와 `priorityboost()` 함수에서 Moq 인지를 구분할 수 있도록 할 것입니다.
그리고 `unmonopolize` 시스템 콜에서는 `is_moq` 를 `0` 으로 세팅하게 하고, 이는 `scheduler()` 함수에서 더이상 Moq에 스케줄링할 프로세스가 없을 경우에 호출하도록 구현할 것입니다.
각 시스템 콜은 `proc.c` 에 함수를 구현한 후 `sysproc.c` 에서 wrapper 함수로 시스템 콜을 등록할 수 있도록 구현할 것입니다.**

### System Call 구현 상세 계획

1. `void yield(void)` : 자신이 점유한 cpu를 양보하는 시스템 콜으로, 이미 `proc.c` 에 `yield()` 함수가 구현되어 있기 때문에, `sysproc.c` 파일에 이를 호출하기만 하는 `void sys_yield(void)` 시스템 콜을 구현할 것입니다.

1. `int getlev(void)` : 프로세스가 속한 큐의 레벨을 반환하는 시스템 콜으로, 이를 위해 `proc.h` 의 `struct proc` 구조체에 `int level` 이라는 프로세스가 속한 queue의 레벨을 저장하는 변수를 추가해주고, Moq의 경우 `99` 의 값을 가지도록 구현할 것입니다.

그리고 `proc.c` 파일에 `int getlev(void)` 함수를 구현하여 `myproc()->level` 을 통해 프로세스가 속한 큐의 레벨을 return하고, `sysproc.c` 파일에 이를 호출하여 바로 return하는 `int sys_getlev(void)` 시스템 콜을 구현할 것입니다.

1. `int setpriority(int pid, int priority)` : 특정 pid를 가지는 프로세스의 priority를 설정하는 시스템 콜입니다. 
L3의 priority 스케줄링을 위해 사용하는 시스템 콜이며, `proc.c` 파일에 `int setpriority(int pid, int priority)` 함수를 구현하고 `sysproc.c` 파일에 이를 호출하여 바로 return하는 `int sys_setpriority(void)` 시스템 콜을 구현할 것입니다.

자세한 구현 내용은 *Implement* 파트에서 코드와 함께 소개하도록 하겠습니다.

2. `int setmonopoly(int pid, int password)` : 특정 pid를 가진 프로세스를 Moq로 이동하고 이를 증명할 암호(자신의 학번)을 받는 시스템 콜입니다. 암호가 일치할 경우 Moq에 존재하는 남은 프로세스의 크기를 반환합니다.
`proc.c` 파일에 `int setmonopoly(int pid, int password)` 함수를 구현하고 `sysproc.c` 파일에 이를 호출하여 바로 return하는 `int sys_setmonopoly(void)` 시스템 콜을 구현할 것입니다.

자세한 구현 내용은 *Implement* 파트에서 코드와 함께 소개하도록 하겠습니다.

1. `void monopolize(void)` : Moq의 프로세스가 CPU를 독점하여 사용하도록 설정하는 시스템콜으로, 앞에서 구현하기로 계획했던 `proc.c` 의 `void monopolize(void)` 함수를 호출하기만 하도록 `sysproc.c` 파일에 `void sys_monopolize(void)` 시스템 콜을 구현할 것입니다.

1. `void unmonopolize(void)` : 독점적 스케줄링을 중지하고 기존의 MLFQ로 돌아가도록 설정하는 시스템콜으로, 앞에서 구현하기로 계획했던 `proc.c` 의 `void unmonopolize(void)` 함수를 호출하기만 하도록 `sysproc.c` 파일에 `void sys_unmonopolize(void)` 시스템 콜을 구현할 것입니다.

*Design* 파트의 구현 계획을 바탕으로 *Implement* 파트에서는 코드와 함께 어떻게 이 구현 계획을 실현하였는지 설명하도록 하겠습니다.

# 3. Implement

## `proc.h`

해당 파일에는 `struct proc` 구조체를 수정하고, `struct queue` 구조체를 선언하였습니다. 

1. 아래와 같이 `struct proc` 구조체에는 프로세스가 속한 큐의 레벨을 저장하는`int queue_level` , L3에서 사용할 프로세스의 우선 순위가 저장된 `int priority` , 프로세스가 현재까지 얼마의 ticks을 수행하였는지에 대한 `int run_ticks` 변수를 선언하였습니다.

```c
/ Per-process state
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

  int queue_level;             // Queue level that process is in (e.g. L0 => 0, L1 => 1, ...)
  int priority;                // Process priority (range of value is 0 ~ 10, the lower value has higher priority)
  int run_ticks;               // Ticks that process has while running  
};
```

1. 아래와 같이 `struct proc_queue` 구조체는 Circular Queue 자료 구조를 사용하여 구현하였고, 각 queue에 할당된 `time quantum` 을 저장하는 `int time_quantum` 변수를 선언하였고, queue에 저장된 프로세스들을 저장하기 위해 `struct proc* proc_list[MAXQUEUESIZE]` 변수를 선언하였습니다.

`MAXQUEUESIZE` 는 `param.h` 파일에 선언해주었고, 최대로 존재할 수 있는 프로세스의 크기인 `NPROC` 보다 Circular Queue로 구현하였기 때문에 값이 1만큼 큰 `65` 의 값을 가지도록 선언하였습니다.

```c
// process queue (e.g. L0, L1, L2, L3, Moq)
struct proc_queue {
  int front;
  int rear;
  int time_quantum;
  struct proc* proc_list[MAXQUEUESIZE];
};
```

```c
// in param.h
...
...
#define MAXQUEUESIZE 65  // maximum size of proc_queue
```

## `queue.c`

`struct proc_queue` 를 다루기 위한 queue 관련 함수(ADT)를 정의한 `queue.c` 파일을 만들었습니다. 해당 파일의 함수에 대해 간단히 설명하면,

1. `proc.c` 에서 `pinit()` 함수에서 각 큐를 init하거나 `priorityboost()` 함수에서 각 큐를 초기화하는 `init`함수입니다. argument로 `time_quantum`을 함께 저장하도록 하였습니다.

```c
// below are the ADT about struct proc_queue : init, is_empty, is_full, ...
// init queue
void 
init(struct proc_queue* q, int tq)
{
    q->front = 0;
    q->rear = 0;
    q->time_quantum = tq;
}
```

1. `enqueue`, `dequeue` 시에 queue의 상태를 파악하거나 `proc.c` 의 `scheduler()` 함수에서 L0~L3 순서대로 큐가 비어있는지 확인하기 위한 `is_empty` 와 `is_full` 함수입니다.

```c
// if queue is empty, then return 1
int 
is_empty(struct proc_queue* q)
{
    return (q->front == q->rear);
}

// if queue is full, then return 1 
int
is_full(struct proc_queue* q)
{
    return (q->front == ((q->rear + 1) % (MAXQUEUESIZE)));
}
```

1. `proc.c` 파일에서 L0~L3 사이에 프로세스를 이동시키거나 스케줄링할 필요가 없는 프로세스(`ZOMBIE` )를 제거하기 위한 `enqueue` 와 `dequeue` 함수입니다.

```c
// enqueue process in queue 
void
enqueue(struct proc_queue* q, struct proc* p)
{
    if(is_full(q)){
        cprintf("queue is full !\nfail to enqueue !\n");
        return;
    }
    q->proc_list[q->rear] = p;
    q->rear = (q->rear+1) % MAXQUEUESIZE;
}

// dequeue process in queue 
void
dequeue(struct proc_queue* q)
{
    q->front = (q->front+1) % MAXQUEUESIZE;
}
```

1. 각 큐에서 FCFS 방식으로 큐에서 프로세스를 선택하여 스케줄링할 프로세스인지 확인하는 `front` 함수입니다.

```c
// return front process that queue has
struct proc*
front(struct proc_queue* q)
{
    return q->proc_list[q->front];
}
```

1. L3에서 `priority` 스케줄링을 할 때는 priority가 높은 프로세스를 찾거나 삭제할 때나,
`setmonopoly`시스템 콜에서 프로세스를 Moq로 이동시킨 경우 L0~L3에 해당 프로세스가 있는 경우 이를 찾고 삭제하기 위해 `search` , `remove` 함수를 구현하였습니다.

```c
/ search specific process in queue
// fail : return -1
// success : return specific process by index that proc_list has
int
search(struct proc_queue* q, struct proc* p)
{
    if(is_empty(q)){
        return -1;
    }
    for(int idx = q->front; idx != q->rear; idx = (idx + 1) % MAXQUEUESIZE){
        if(q->proc_list[idx] == p)
        return idx;
    }
    return -1;
}

// remove specific process by index that proc_list has
void 
remove(struct proc_queue* q, int idx)
{
    for(; idx != q->rear; idx = (idx+1) % MAXQUEUESIZE){
        q->proc_list[idx] = q->proc_list[(idx + 1) % MAXQUEUESIZE];
    } 
    q->rear = (q->rear-1 + MAXQUEUESIZE) % MAXQUEUESIZE;
}
```

1. `setmonopoly` 시스템 콜에서 Moq의 크기를 반환하는데 사용하기 위한 `size` 함수입니다.

```c
// return current queue size
int
size(struct proc_queue *q)
{
    return ((q->rear - q->front + MAXQUEUESIZE) % MAXQUEUESIZE);
}
```

위 함수들은 전부 다른 파일에서 사용하기 위해 `defs.h` 파일에 선언해두었습니다.

```c
// in defs.h
...
...
// queue.c
void            init(struct proc_queue*, int);
int             is_empty(struct proc_queue*);
int             is_full(struct proc_queue*);
void            enqueue(struct proc_queue*, struct proc*);
void            dequeue(struct proc_queue*);
struct proc*    front(struct proc_queue*);
int             search(struct proc_queue*, struct proc*);
void            remove(struct proc_queue*, int);
int             size(struct proc_queue*);
```

## `trap.c`

`priorityboost` 를 위해 `Global ticks` 값을 관리하고, 타이머 인터럽트가 발생시 현재 실행중인 프로세스의 `run_ticks` 를 증가시켜 큐의 `time quantum` 값과 비교하기 위해 `trap.c` 에 아래의 코드를 추가하였습니다.

1. 타이머 인터럽트가 발생시 `ticks++;` 만 하던 것과 달리 `ticks == 100` 인 조건에서는 `ticks = 0` 으로 초기화하고, `proc.c` 에 정의된 `priorityboost` 함수를 호출하도록 수정하였습니다.

```c
//PAGEBREAK: 41
void
trap(struct trapframe *tf)
{
  if(tf->trapno == T_SYSCALL){
    if(myproc()->killed)
      exit();
    myproc()->tf = tf;
    syscall();
    if(myproc()->killed)
      exit();
    return;
  }

  switch(tf->trapno){
  case T_IRQ0 + IRQ_TIMER:
    if(cpuid() == 0){
      acquire(&tickslock);
      ticks++;
      if(ticks == 100){
        ticks = 0;
        priorityboost();
      }
      wakeup(&ticks);
      release(&tickslock);
    }
    lapiceoi();
    break;
```

1. `Global ticks` 가 1 증가할 때마다, 현재 실행중인 프로세스의 `run_ticks` 도 1 증가시켜서 실행중인 프로세스가 속한 큐에 할당된 `time quantum` 과 비교하기 위해 `myproc()→run_ticks++;` 코드를 수행하고 `yield()` 함수를 호출하도록 수정하였습니다.

```c
// Force process to give up CPU on clock tick.
  // If interrupts were on while locks held, would need to check nlock.
  if(myproc() && myproc()->state == RUNNING && tf->trapno == T_IRQ0+IRQ_TIMER){
    myproc()->run_ticks++;
    yield();
  }
```

## `proc.c`

이번 과제에서 가장 중요한 구현이 포함된 파일입니다. 위에서 봤던 `trap.c` 파일에서 `yield()` 함수를 호출하면 기존 xv6의 RR 스케줄링에서는 바로 자신의 process를 넘기고 `RUNNABLE` 한 프로세스를 찾는 것과 달리, 

L0→L1→L2→L3 순으로 `RUNNABLE` 한 프로세스를 찾고 `monopolize` 시스템 콜이 호출되어 Moq 상태인 경우 Moq 에서만 FCFS 스케줄링을 진행하도록 수정해야 합니다.

이를 어떻게 구현하였는지 아래에서 단계별로 설명하도록 하겠습니다.

### `queue 선언 및 글로벌 변수 선언`

아래와 같이 L0~L3는 `struct proc_queue mlfq[4]`; 를 통해 구조체 배열에 index 별로 선언해주었고, moq는 따로 `struct proc_queue moq`; 를 통해 선언해주었습니다.

그리고 현재 Moq를 스케줄링하고 있는 상태인지 MLFQ를 스케줄링하고 있는 상태인지를 저장하기 위한 글로벌 변수로 `int is_moq = 0;` 를 선언하였고, `monopolize` 시스템 콜이 호출되기 전에는 기본적으로 MLFQ 스케줄링을 하기 때문에 MOQ를 스케줄링하고 있지 않다는 뜻인 `0` 으로 초기화하였습니다.

그리고, `unmonopolize` 시스템 콜 호출시 `Global ticks` 를 0으로 초기화 하기 때문에 `extern uint ticks;` 을 통해 해당 변수를 `proc.c` 에도 사용할 수 있도록 선언하였습니다.

### `void pinit(void)`

해당 함수는 가장 먼저 `ptable` 을 `init` 해주는 함수입니다. 따라서, `ptable` 이 `init` 될 때, MLFQ와 Moq도 함께 init하여 xv6가 부팅될 때, 모든 큐가 init 되도록 아래와 같이 구현하였습니다.

`init` 시에 각 queue의 `time_quantum`은 과제 명세와 같이 `2*i + 2`의 값을 넣어주었고, Moq의 경우 `time_quantum`이 의미가 없기 때문에 0으로 초기화해주었습니다.

```c
void
pinit(void)
{
  initlock(&ptable.lock, "ptable");
  acquire(&ptable.lock);
  for(int i = 0; i < 4; i++){
    init(&mlfq[i], 2*i + 2);
  }
  init(&moq, 0);
  release(&ptable.lock);
}
```

### `void scheduler(void)`

스케줄링이 진행되는 스케줄러 함수입니다. 

1. 가장 먼저, `is_moq` 변수에 `1` 이 저장되어있는지 확인하여, Moq 스케줄링 상태인지 확인합니다. Moq 상태인 경우 `unmonopolize`시스템 콜이 호출되기 이전에는 MLFQ 스케줄링을 하지 않고 계속 Moq 스케줄링을 해야하기 때문입니다.

만약 `is_moq` 변수가 `1` 으로 세팅되어 Moq 상태라면, Moq가 비어있는지 확인하고 비어있다면 자동으로 `unmonopolize` 함수를 호출하여 Moq가 종료되도록 합니다.

Moq가 비어있지 않다면, **FCFS**에 따라 가장 먼저 저장된 프로세스를 `front` 함수를 통해 가져온 후 해당 프로세스의 `state` 가 `ZOMBIE` 라면 해당 프로세스가 더이상 사용되지 않는 상태이므로 `dequeue` 를 통해 Moq에서 삭제해주고 `continue;`코드를 수행하여 `for(;;)`를 통해 다시 새로운 프로세스를 찾습니다.

만약 `ZOMBIE` 가 아닌데 `SLEEPING` , `UNUSED` , `EMBRYO` 상태라면 현재는 아니지만, 이후 스케줄링 될 수 있는 잠재적인 프로세스이므로 일단 계속 `for(;;)` 을 통해 해당 프로세스를 가리키게 해서 **busy waiting** 을 수행합니다.

FCFS에 따라 Moq는 먼저 들어온 프로세스가 `ZOMBIE`가 아닌 경우에 한해서, `RUNNABLE`이 아니더라도 기다렸다가 먼저 수행해야 되기 때문이라고 생각했기 때문입니다.

이 경우를 제외한다면, `RUNNABLE` 인 상태이기 때문에 해당 프로세스를 스케줄링해줍니다.

`trap.c` 에서 `yield` 함수가 호출되어도 현재 프로세스가 끝나지 않았다면, Moq의 `front` 에 계속 존재하기 때문에 다른 프로세스에게 cpu를 넘겨주지 않고 `yield`콜 이전까지 수행했던 흐름을 계속 수행할 수 있게 됩니다.

```c
for(;;){
    // Enable interrupts on this processor.
    sti();

    // Loop over process table looking for process to run.
    acquire(&ptable.lock);
    
    // moq
    if(is_moq){
      // cprintf("in moq\n");
      // if moq is empty, call unmonopolize()
      if(is_empty(&moq)){
        unmonopolize();
        release(&ptable.lock);
        continue;
      }

      p = front(&moq);
      // dequeue ZOMBIE
      if(p->state == ZOMBIE){
        dequeue(&moq);
        release(&ptable.lock);
        continue;
      }

      if(p->state == SLEEPING  || p->state == UNUSED || p->state == EMBRYO){
        release(&ptable.lock);
        continue;
      }

      c->proc = p;
      switchuvm(p);
      p->state = RUNNING;

      swtch(&(c->scheduler), p->context);
      switchkvm();

      // Process is done running for now.
      // It should have changed its p->state before coming back.
      c->proc = 0;
      release(&ptable.lock);
      continue;
    }
```

1. `is_moq` 가 `0` 이라면 위의 조건에 걸리지 않게 되므로 아래로 내려와 MLFQ 스케줄링을 진행합니다.

L0→L1→L2→L3 순서로 RUNNABLE한 프로세스를 찾고 스케줄링을 하기 위해 큐가 비어있는지 확인하는 조건문을 `mlfq[0]`부터 시작하여 마지막에 `mlfq[3]`이 위치하도록 구현합니다.

그럼 L0의 경우 먼저, `mlfq[0]` 이 비었는지 확인하고, 비어있지 않다면, `mlfq[0]` 의 `front` 를 가져옵니다. 그리고, 위의 Moq와 같은 방식대로 `state` 가 `ZOMBIE`면 큐에서 제거하고 `continue;` 를 통해 다시 `for(;;)` 으로 돌아옵니다.

그러면 다시 `front` 를 가져온 후 해당 프로세스가 `RUNNABLE` 이 아닌 경우 `Moq` 와 달리 여기서 **busy waiting** 을 하며 기다리지 않고, 

성능을 높이기 위해 최대한 빨리 `RUNNABLE` 한 프로세스부터 수행하기 위해 `dequeue` → `enqueue` 를 같은 큐에 대해 수행하여 해당 프로세스들을 queue의 마지막으로 보낸 후 `continue;` 코드 이후에 다시 `for(;;)` 로 돌아올 때는 현재 `front` 이후에 저장된 프로세스를 가리키도록 합니다.

그리고, `RUNNABLE` 한 프로세스를 찾은 경우 해당 프로세스의 `run_ticks` 가 해당 큐의 `time_quantum` 보다 크거나 같다면, 큐에 할당된 time quantum을 전부 사용한 것이므로, `mlfq[0]` 은 해당 프로세스가 홀수인 경우 `mlfq[1]`에 넣고 짝수인 경우 `mlfq[2]` 에 넣습니다.
이후 `mlfq[0]`에서 해당 프로세스는 `dequeue`에 의해 삭제되게 됩니다.

만약 `RUNNABLE` 하고, `run_ticks` 가 아직 time quantum을 다 쓰지 않았다면, `front`에는 이미 수행중이었던 프로세스가 계속 저장되어 있기 때문에, 해당 프로세스를 계속 수행할 수 있게 됩니다.

```c
// L0
    if(!is_empty(&mlfq[0])){
      // cprintf("in L0\n");
      p = front(&mlfq[0]);

      // dequeue ZOMBIE
      if(p->state == ZOMBIE){
        dequeue(&mlfq[0]);
        release(&ptable.lock);
        continue;
      }

      if(p->state == SLEEPING || p->state == UNUSED || p->state == EMBRYO){
        dequeue(&mlfq[0]);
        enqueue(&mlfq[0], p);
        release(&ptable.lock);
        continue;
      }

      if(p->run_ticks >= mlfq[0].time_quantum && p->state == RUNNABLE){
        p->run_ticks = 0;
        if(p->pid % 2 == 1){
          p->queue_level = 1;
          enqueue(&mlfq[1], p);
        }
        else{
          p->queue_level = 2;
          enqueue(&mlfq[2], p);
        }
        dequeue(&mlfq[0]);
        release(&ptable.lock);
        continue;
      }

      c->proc = p;
      switchuvm(p);
      p->state = RUNNING;

      swtch(&(c->scheduler), p->context);
      switchkvm();

      // Process is done running for now.
      // It should have changed its p->state before coming back.
      c->proc = 0;
      release(&ptable.lock);
      continue;
    }

```

1. L1의 경우도 L0와 수행 과정은 동일하지만, 프로세스가 time quantum을 전부 사용한 경우 `pid` 에 따라 다음 큐를 선택하는 것이 아닌, 무조건 L3로 `enqueue` 되도록 하는 부분만 차이가 나도록 구현하였습니다.

```c
// L1
    if(!is_empty(&mlfq[1])){
      // cprintf("in L1\n");
      p = front(&mlfq[1]);

      // dequeue ZOMBIE or UNUSED process
      // if(p->state != RUNNABLE && p->state != RUNNING && p->state != SLEEPING){
      if(p->state == ZOMBIE){
        dequeue(&mlfq[1]);
        release(&ptable.lock);
        continue;
      }

      if(p->state == SLEEPING || p->state == UNUSED || p->state == EMBRYO){
        dequeue(&mlfq[1]);
        enqueue(&mlfq[1], p);
        release(&ptable.lock);
        continue;
      }

      if(p->run_ticks >= mlfq[1].time_quantum && p->state == RUNNABLE){
        p->run_ticks = 0;
        p->queue_level = 3;
        enqueue(&mlfq[3], p);
        dequeue(&mlfq[1]);
        release(&ptable.lock);
        continue;
      }

      c->proc = p;
      switchuvm(p);
      p->state = RUNNING;

      swtch(&(c->scheduler), p->context);
      switchkvm();

      // Process is done running for now.
      // It should have changed its p->state before coming back.
      c->proc = 0;
      release(&ptable.lock);
      continue;
      }
```

1. L2 또한 L1과 완전히 동일한 구현 로직에 의해 구현되었습니다.

```c
// L2
    if(!is_empty(&mlfq[2])){
      // cprintf("in L2\n");
      p = front(&mlfq[2]);
      
      // dequeue ZOMBIE
      if(p->state == ZOMBIE){
        dequeue(&mlfq[2]);
        release(&ptable.lock);
        continue;
      }

      if(p->state == SLEEPING || p->state == UNUSED || p->state == EMBRYO){
        dequeue(&mlfq[2]);
        enqueue(&mlfq[2], p);
        release(&ptable.lock);
        continue;
      }

      if(p->run_ticks >= mlfq[2].time_quantum && p->state == RUNNABLE){
        p->run_ticks = 0;
        p->queue_level = 3;
        enqueue(&mlfq[3], p);
        dequeue(&mlfq[2]);
        release(&ptable.lock);
        continue;
      }

      c->proc = p;
      switchuvm(p);
      p->state = RUNNING;

      swtch(&(c->scheduler), p->context);
      switchkvm();

      // Process is done running for now.
      // It should have changed its p->state before coming back.
      c->proc = 0;
        
      release(&ptable.lock);
      continue;
    }
```

1. L3의 경우 L0, L1, L2와 달리 priority 스케줄링을 진행하고, time quantum을 전부 사용해도 **priorityboosting**이 일어나지 않는 한 계속 L3에 위치하며 해당 프로세스의 `priority` 값과 `run_ticks` 값만 바뀌기 때문에 위의 구현과 차이가 존재합니다.

먼저, L0~L2 처럼 해당 큐가 비어있는지 확인하고 `priority` 가 가장 높은 프로세스를 찾기 위해 `int highest_priority = -1;` 이라는 변수를 선언하고 초기화해줍니다. 
가장 낮은 `priority` 값이 `0` 이므로 처음엔 `-1` 값으로 초기화하였습니다.

그리고 `mlfq[3]`을 순회하며 `mlfq[3]`에 저장된 process의 `priority` 를 비교하며 가장 높은 `priority` 를 가지는 프로세스를 `p` 에 저장하여 해당 프로세스를 가져옵니다.

이후 L0~L2에서처럼 해당 프로세스의 `state`가 `ZOMBIE` 라면 해당 큐에서 삭제하는데, 여기서는 `front` 의 프로세스를 가져온 것이 아니기 때문에, `search` , `remove` 함수를 통해 해당 프로세스를 큐에서 찾아서 제거합니다.

그리고 L0~L2에서처럼 똑같이 `ZOMBIE` 와 `RUNNABLE` 이 아닌 경우 프로세스를 `remove` 하고 다시 `enqueue` 하여 제일 뒤로 보냅니다.

여기서 사실 같은 큐 내에서는 queue에 저장된 순서가 아닌 priority에 영향을 받기 때문에 해당 코드가 크게 성능 개선에 많은 역할을 하지는 않을 것으로 예상되지만,
앞에서 `priority` 가 가장 큰 프로세스를 찾을 때, `>=` 조건이 아닌 `>` 조건으로 찾기 때문에 `RUNNABLE`이 아닌 프로세스가 뒤로 가면 `p`에 저장될 확률이 적기 때문에 이렇게 구현하였습니다.

그리고 아래에서 찾은 프로세스가 `RUNNABLE` 이라면 `run_ticks` 를 비교하여 해당 프로세스가 time quantum을 전부 사용한 경우 `run_ticks` 를 `0` 으로 초기화해주고, `priority` 가 `0`보다 큰 경우 `-1` 을 해주도록 구현하였습니다.
여기서는 더이상 다른 큐로 이동시킬 일은 없기 때문에, `dequeue or remove` , `enqueue` 가 쓰이지 않았습니다.

```c
// L3
    if(!is_empty(&mlfq[3])){
      // cprintf("in L3\n");
      p = (void*)0;
      int highest_priority = -1;
      for(int idx = mlfq[3].front; idx != mlfq[3].rear; idx = (idx + 1) % MAXQUEUESIZE){
        if(mlfq[3].proc_list[idx]->priority > highest_priority){
            p = mlfq[3].proc_list[idx];
            highest_priority = mlfq[3].proc_list[idx]->priority;
        }
      }
      
      // dequeue ZOMBIE or UNUSED process
      // if(p->state != RUNNABLE && p->state != RUNNING && p->state != SLEEPING){
      if(p->state == ZOMBIE){
        int idx = search(&mlfq[3], p);
        remove(&mlfq[3], idx);
        release(&ptable.lock);
        continue;
      }

      if(p->state == SLEEPING || p->state == UNUSED || p->state == EMBRYO){
        int idx = search(&mlfq[3], p);
        remove(&mlfq[3], idx);
        enqueue(&mlfq[3], p);
        release(&ptable.lock);
        continue;
      }
      
      if(p->run_ticks >= mlfq[3].time_quantum){
        p->run_ticks = 0;
        if(p->priority > 0){
          p->priority--;
        }
        release(&ptable.lock);
        continue;
      }

      c->proc = p;
      switchuvm(p);
      p->state = RUNNING;

      swtch(&(c->scheduler), p->context);
      switchkvm();

      // Process is done running for now.
      // It should have changed its p->state before coming back.
      c->proc = 0;
        
      release(&ptable.lock);
      continue;
    }
```

### `void priorityboost(void)`

`trap.c` 에서 `ticks == 100` 일때, `tick = 0;` 으로 초기화하고 `priorityboost`함수를 호출하는데, 해당 함수가 여기에 구현되어 있습니다.

먼저 `is_moq` 변수를 참조하여 Moq의 경우 priority boosting이 일어나지 않기 때문에 해당 함수를 수행하지 않고 바로 `return;` 을 통해 해당 함수를 종료하고 Moq가 아닌 경우, L0~L3까지 MLFQ를 전부 `init` 하여 초기화하고, `ptable` 을 순회하며 `queue_level != 99 && state == RUNNABLE` 인 조건을 가진 process들을 전부 `run_ticks`를 초기화하고 다시 L0으로 재조정하는 함수를 구현하였습니다.

```c
void 
priorityboost(void)
{
  if(is_moq) return;

  acquire(&ptable.lock);
  for(int i = 0; i < 4; i++){
    init(&mlfq[i], 2*i + 2);
  }
  for(int i = 0; i < NPROC; i++){
    if (ptable.proc[i].queue_level != 99 && ptable.proc[i].state == RUNNABLE){
    // if (ptable.proc[i].queue_level != 99 && (ptable.proc[i].state == RUNNABLE || ptable.proc[i].state == SLEEPING)){
      // cprintf("pid is %d\n", ptable.proc[i].pid);
      ptable.proc[i].queue_level = 0;
      ptable.proc[i].run_ticks = 0;
      enqueue(&mlfq[0], &ptable.proc[i]);
    }
  }
  release(&ptable.lock);

  // for(int i = 1; i < 4; i++){
  //   for(int idx = mlfq[i].front; idx != mlfq[i].rear; idx = (idx + 1) % MAXQUEUESIZE){      
  //     mlfq[i].proc_list[idx]->queue_level = 0;
  //     mlfq[i].proc_list[idx]->run_ticks = 0;
  //     enqueue(&mlfq[0], &ptable.proc[i]);
  //   }
  //   init(&mlfq[i], 2 * i + 2);
  // }
  // release(&ptable.lock);
}
```

주석 부분은 priority boosting 과정에서 과제의 test 케이스와 다른 결과가 나온 것에 대한 해결책을 수정하던 과정입니다. 이는 뒤의 *Trouble Shooting* 파트에서 설명하도록 하겠습니다.

아래는 시스템 콜을 구현하기 위해 정의한 함수들입니다.

### `int getlev(void)`

*Design* 파트에서 설명했던 대로 현재 프로세스의 `queue_level` 을 리턴하는 함수입니다.

```c
int
getlev(void)
{
  return myproc()->queue_level;
}
```

### `int setpriority(int pid, int priority)`

*Design* 파트에서 설명했던 대로 `pid`를 가진 프로세스의 `priority` 를 설정하는 함수입니다.

1. `priority` 가 0 이상 10 이하가 아닌 경우 -2를 리턴합니다.
2. `priority` 값이 0 이상 10 이하인 경우`ptable` 에서 프로세스를 순회하며 `argument` 인 `pid` 와 같은 프로세스를 찾은 경우 해당 프로세스의 `priority` 를 `argument` 의 `priority` 값으로 설정하고 0을 리턴합니다.
3. 만약 `ptable` 을 전부 순회하여 마지막 인덱스 값인 `NPROC-1` 에 도달해서도 `pid` 가 같지 않다면, 해당 `argument` 로 받은 `pid` 가 현재 프로그램에 존재하지 않는 프로세스이기 때문에 -1을 리턴합니다.

### `int setmonopoly(int pid, int password)`

*Design* 파트에서 설명했던 대로 `pid`를 가진 프로세스를 Moq로 이동시키는 함수입니다.

1. `argument`로 받은 `password` 가 자신의 학번과 다르다면 -2를 리턴합니다.

2. `password` 가 일치하는 경우, 현재 프로세스를 Moq에 넣으려고 한다면, `if(myproc()->pid == pid)` 를 통해 확인하여 -4를 리턴합니다.

3. `password` 가 일치하는 경우, 현재 프로세스가 아닌 다른 프로세스를 Moq에 넣으려고 한다면 `ptable` 을 순회하며 아래의 조건에 따라 해당 `pid` 를 가진 프로세스를 찾습니다. 
이 프로세스가 Moq에 존재하는지 확인하여 존재하는 경우 -3을 리턴합니다.

```c
if(ptable.proc[i].pid == pid){
      if(search(&moq, &ptable.proc[i]) != -1)
```

1. 3.에 의해 찾은 프로세스가 Moq에 존재하지 않는다면, L0~L3까지 MLFQ를 순회하며 해당 프로세스를 찾아서 그 프로세스를 기존의 MLFQ에서 제거하고 `queue_level` 을 Moq에 속한 프로세스임을 나타내는 `99`로 설정한 다음 Moq에 `enqueue` 를 통해 이동시켜줍니다.
이 경우 Moq에 남은 프로세스의 크기를 `size` 함수를 통해 return 해줍니다.

1. `password` 가 일치하지만, 해당 `pid` 를 가진 프로세스가 존재하지 않는 경우 `setpriority` 함수에서 사용한 조건과 같이 -1을 리턴합니다.

```c
int 
setmonopoly(int pid, int password)
{
  if(password != 2021093518){
    return -2;
  }
  acquire(&ptable.lock);
  if(myproc()->pid == pid){
    release(&ptable.lock);
    return -4;
  }

  int prev_process_index;
  for(int i = 0; i < NPROC; i++){
    // find and delete process in L0~L3
    if(ptable.proc[i].pid == pid){
      if(search(&moq, &ptable.proc[i]) != -1){
        release(&ptable.lock);
        return -3;
      }
      for(int j = 0; j < 4; j++){
        if((prev_process_index = search(&mlfq[i], &ptable.proc[i])) != -1){
          remove(&mlfq[i], prev_process_index);
          break;
        }
      }
      ptable.proc[i].queue_level = 99;
      enqueue(&moq, &ptable.proc[i]);
      release(&ptable.lock);
      return size(&moq);
    }
    if(i == NPROC-1 && ptable.proc[i].pid != pid){
      release(&ptable.lock);
      return -1;
    }
  }
  return -1;
}
```

### `void monopolize(void)`

*Design* 파트에서 설명했던 대로 Moq 스케줄링을 하기 위해 `is_moq` 변수를 `1` 로 세팅합니다.

```c
void 
monopolize(void)
{
  is_moq = 1;
  return;
}
```

### `void unmonopolize(void)`

*Design* 파트에서 설명했던 대로 Moq 에 프로세스가 존재하지 않는 경우 Moq 스케줄링을 끝내고 MLFQ 스케줄링을 위해 `is_moq` 변수를 `0` 로 세팅하고 `ticks`를 `0`으로 초기화 합니다.

```c
void 
unmonopolize(void)
{
  is_moq = 0;
  acquire(&tickslock);
  ticks = 0;
  release(&tickslock);
  return;
}
```

## `sysproc.c`

해당 파일에는 우리가 유저 프로그램에서 사용할 시스템 콜을 구현해두었습니다. 해당 시스템 콜에 대한 설명은 *Design* 파트에서 설명했던 구현 계획과 같고 간단히 `proc.c` 에서 구현한 함수를 호출하거나 리턴하는 wrapper 함수로 구현하였습니다.

시스템 콜을 통해 유저 프로그램에서 `argument`를 받기 위해서 `int` argument의 경우 `argint()` 함수를 사용하였고, argument가 존재하지 않는 경우 -1을 리턴하도록 하였습니다.

```c
// system call of Project 02
void
sys_yield(void)
{
  yield();
  return;
}

// return level of current process
int
sys_getlev(void)
{
  return getlev();
}

int
sys_setpriority(void)
{
  int pid;
  int priority;

  // if argument pid or priority does not exist, return -1
  if(argint(0, &pid) < 0 || argint(1, &priority) < 0){
    return -1;
  }
  return setpriority(pid, priority);
}

int
sys_setmonopoly(void)
{
  int pid;
  int password;
  // if argument pid or password does not exist, return -1
  if(argint(0, &pid) < 0 || argint(1, &password) < 0){
    return -1;
  }
  return setmonopoly(pid, password);
}

void
sys_monopolize(void)
{
  monopolize();
  return;
}

void
sys_unmonopolize(void)
{
  unmonopolize();
  return;
}
```

## `syscall.c`, `syscall.h` , `user.h` , `usys.S`

아래 파일에서 시스템 콜을 등록하기 위해 **Project 01**에서 했던 과정에 따라 각 시스템 콜을 구현해두었습니다.

```c
// in syscall.c
...
...
extern int sys_yield(void);
extern int sys_getlev(void);
extern int sys_setpriority(void);
extern int sys_setmonopoly(void);
extern int sys_monopolize(void);
extern int sys_unmonopolize(void);
...
...
[SYS_yield]   sys_yield,
[SYS_getlev]  sys_getlev,
[SYS_setpriority]  sys_setpriority,
[SYS_setmonopoly]  sys_setmonopoly,
[SYS_monopolize]   sys_monopolize,
[SYS_unmonopolize] sys_unmonopolize,
...
```

```c
// in syscall.h
...
...
#define SYS_yield  23
#define SYS_getlev 24
#define SYS_setpriority 25
#define SYS_setmonopoly 26
#define SYS_monopolize  27
#define SYS_unmonopolize 28
```

```c
// in user.h
...
void yield(void);
int getlev(void);
int setpriority(int, int);
int setmonopoly(int, int);
void monopolize(void);
void unmonopolize(void);
```

```nasm
// in usys.S
...
SYSCALL(yield)
SYSCALL(getlev)
SYSCALL(setpriority)
SYSCALL(setmonopoly)
SYSCALL(monopolize)
SYSCALL(unmonopolize)
```

## `Makefile`

`Makefile` 에 우리가 만든 `queue.c` 파일을 결과를 테스트 할 `mlfq_test.c` 파일을 등록하였습니다.

```makefile
OBJS = \
	bio.o\
	...
	...
	queue.o\
	
	...
	
	UPROGS=\
	_cat\
	...
	...
	_mlfq_test\
	
	...
	
	EXTRA=\
	mkfs.c ulib.c user.h cat.c echo.c forktest.c grep.c kill.c\
	...
	printf.c umalloc.c project01.c mlfq_test.c\
	...
```

# 3. Result

`xv6-public` 디렉토리로 이동하신 후

`make`

`make fs.img`

`./bootxv6.sh`

`./mlfq_test`
를 순서대로 입력하시면 테스트 결과를 확인하실 수 있습니다.

## Test 1

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/54ce9bdf-7ef2-4d06-bde7-641aea0e7f5f/Untitled.png)

과제 테스트의 결과와 동일하게 홀수 `pid` 를 가진 프로세스가 L0이후 L1으로 이동하고 짝수는 L2로 이동하기 때문에, 홀수 `pid` 의 프로세스가 짝수 `pid` 의 프로세스보다 더 빠르게 종료되는 것을 확인할 수 있습니다.

하지만, 과제 명세의 테스트 예시와 비교하여 홀수 `pid` 의 프로세스의 경우 L0와 L1에 있는 시간이 너무 짧고 L3에 있는 시간이 너무 긴 문제가 발생하였습니다. 이를 *Trouble Shooting*에서 다시 말씀드리도록 하겠습니다.

## Test 2

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/f2353a3c-7b54-48ff-852f-2ae4f6e3b158/Untitled.png)

안타깝게도 Test 2의 경우는 과제 명세의 예시와 달리 큰 값의 `pid`를 가지는 프로세스가 먼저 종료되지 않고 비교적 무작위로 종료되는 결과가 발생하였습니다. 이는 L3의 `priority` 의 구현과 관련된 문제라고 생각하였고, Trouble Shooting에서 다시 말씀드리도록 하겠습니다.

## Test 3

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/6e53a41b-e7aa-46ec-8309-cf2b2d2291ef/Untitled.png)

Test 3의 경우 loop를 돌때마다 `sleep` 시스템 콜이 호출되어 `sleep` 상태에 있는 동안 스케줄링 되지 않고 다른 프로세스가 실행될 수 있기 때문에 거의 동시에 모든 프로세스가 작업을 끝내게 되어 한번에 출력이 나오는 결과로 인해 출력이 조금 엉킨 모습을 확인할 수 있습니다.

그러나 대부분 L0에 머물고 20 → 21 → 22 → 23 → 24 → 25 → 27 → 26 순서대로 `pid` 가 작은 프로세스가 먼저 끝나는 논리적 결과는 일치하도록 출력되었습니다.

## Test 4

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/576d5e5e-b738-41ae-ba3d-cfc1ed30cd1b/Untitled.png)

Test 4의 경우 과제 명세의 테스트 결과와 같이 홀수인 프로세스들은 Moq에 저장되어 Moq 스케줄링을 하고 짝수인 프로세스들은 MLFQ 스케줄링을 하는 것으로 정상적으로 결과가 나왔고,

Moq에서 FCFS에 따라 스케줄링이 진행되므로 `pid` 가 작은 프로세스가 먼저 종료되었습니다.

# 4. Trouble Shooting

1. 과제 명세의 테스트 결과와 달리 Test1에서 process의 순서는 같지만 `pid`가 짝수인 프로세스보다 `pid`가 홀수인 프로세스가 과제 명세의 테스트와 비교해서 매우 L0와 L1에 머무는 시간이 적고, L3에 머무는 시간이 많은 것으로 나왔습니다.

이는 `priorityboost` 함수에서 L0로 모든 프로세스를 이동시키는 과정에서 문제가 발생했다고 예상하였고, 혹시 `RUNNABLE`한 프로세스만 이동시킨 것이 문제가 된다고 생각하여 아래와 같이 `ZOMBIE` 상태가 아닌 모든 프로세스를 이동시키려고 해봤는데, 이렇게 하는 경우 `./bootxv6` 실행 이후 shell의 부팅이 되지 않고 `init process (pid == 1)` 인 프로세스에서 멈추는 것을 발견하였습니다.

```c
 for(int i = 1; i < 4; i++){
    for(int idx = mlfq[i].front; idx != mlfq[i].rear; idx = (idx + 1) % MAXQUEUESIZE){      
      cprintf("pid is %d\n", ptable.proc[i].pi
      if(mlfq[i].proc_list[idx]->state != ZOMBIE){
	      mlfq[i].proc_list[idx]->queue_level = 0;
	      mlfq[i].proc_list[idx]->run_ticks = 0;
	      enqueue(&mlfq[0], &ptable.proc[i]);
      }
    }
    init(&mlfq[i], 2 * i + 2);
  }
  release(&ptable.lock);
```

해당 문제를 계속 고치려고 해보았지만, 쉘이 실행되지 않는 문제로 인해 해결하지 못하였고, `sleep` 과 `wakeup1`, `wakeup` 함수와 관련된 문제라고 생각하여 앞으로 계속 공부해보고 해당 프로젝트의 수행이 테스트 결과와 잘 맞아떨어지도록 구현해볼 계획입니다.

1. Test 2에서 priority가 큰(`pid`가 큰) 프로세스가 먼저 실행이 끝나는 것이 아니라 무작위로 실행이 끝나는 결과가 나오게 되었습니다. 이는 L3에서 priority 스케줄링이 잘못된 결과라는 것을 유추해볼 수 있었습니다.

해당 문제도 혹시 `RUNNABLE` `state` 가 아닌 다른 `state` 의 프로세스를 가져와서 그런 것이 아닐까라고 생각이 들었지만, 사실 `RUNNABLE` 이 아닌 `state` 를 가져오더라도 아래에서 `if` 조건을 통해 `RUNNABLE` 이 아닌 프로세스는 전부 `remove` 되거나 queue 의 뒤로 이동하게 될텐데 그 문제는 아닐 것이라고 생각했습니다.

```
p = (void*)0;
      int highest_priority = -1;
      for(int idx = mlfq[3].front; idx != mlfq[3].rear; idx = (idx + 1) % MAXQUEUESIZE){
        if(mlfq[3].proc_list[idx]->priority > highest_priority){
            p = mlfq[3].proc_list[idx];
            highest_priority = mlfq[3].proc_list[idx]->priority;
        }
      }
```

위 코드에서 `highest_priority` 를 정할 때, `if(mlfq[3].proc_list[idx]->state == X)` 에서 X 조건을 바꿔보면서 테스트 해봤을 때, 쉘이 실행되지 않거나 결과가 달라지지 않는 것을 통해 `sleep` 과 `wakeup1`, `wakeup` 함수와 관련된 문제이거나 `SLEEPING` 프로세스를 잘못 처리해서 생긴 문제가 아닐까라는 생각이 들었습니다.

과제 제출 이후 앞으로 계속 공부해보고 해당 프로젝트의 수행이 테스트 결과와 잘 맞아떨어지도록 계속 고쳐보며 새로 구현해볼 계획입니다.