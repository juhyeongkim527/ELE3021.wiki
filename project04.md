# Design

이번 과제의 목표는 수업 시간에 배운 **Memory Management**의 기술 중 하나인 **Virtual Memory**를 사용함으로써 얻을 수 있는 장점 중 하나인 **Copy-on-Write** 기술을 xv6에 구현해보는 것입니다.

기존 xv6에서는 `fork()` 콜을 호출 시, Parent process의 모든 physical memory address space 공간을 복사해서 Child process가 같은 physical memory address space를 가지게 됩니다.

그러나 이 방식은 Parent process의 address space 크기가 매우 크다면, 

1. Child process에게 해당 address space를 복사하는 시간이 매우 오래 걸리며, 
2. 대부분 process는 `fork()` 콜 이후 `exec()` 콜 호출을 통해 서로 다른 실행 흐름을 가져가기 때문에 Parent process와 완전히 똑같은 address space를 그대로 복사해서 가져가는 것 자체가 매우 시간적인 측면에서나 메모리 공간 활용 측면에서 비효율적일 수 있습니다.

따라서, VM과 **Paging** 기법을 사용하는 xv6에서 COW를 구현하면 훨씬 효율적인 Memory Mangement를 구현할 수 있을 것입니다.

## CoW (Copy-on-Write)

먼저 이번 과제의 CoW 구현을 계획하기 전에, CoW가 어떤 것인지에 대해 설명하며 함께 기존 xv6의 기존 시스템 콜인 `fork()` 루틴을 문제 없이 실행할 수 있도록 구현 계획에 대해 설명해보도록 하겠습니다.

**CoW(Copy-on-Write)**는 Parent process가 `fork()` 콜 호출 시, 기존과 달리 Parent process의 physical memory address space를 전부 Child process에게 복사하는 것이 아닌, **Parent process의 physical memory address space를 공유하는 것입니다.** 

Parent proces의 address space를 공유하다가 만약 아래와 같은 상황이 발생하면,

1. Child process가 `exec()` 시스템 콜을 호출하여 새로운 실행 흐름을 가져가는 경우
2. Child process가 Parent process와 공유하는 address space의 값을 변경하려고 하는 경우(Write) 

그때서야, Child process가 기존 `fork()` 콜과 같이 Parent process의 address space를 공유하는 것이 아닌 **복사를 하여 자신의 physical address space를 가지게 됩니다.**

따라서 `fork()` 콜 호출 당시, Parent process의 address space를 Child process에게 전부 복사하는 overhead를 매우 줄일 수 있고, 메모리 공간의 활용에도 매우 효율을 가져갈 수 있습니다.

그리고 xv6에서는 **Paging** 기법을 사용하여 virtual memory address space와 physical memory address space를 특정 크기의 Page로 나누어, 이를 **Page table에** mapping 정보를 저장하여 관리합니다.

그래서 CoW를 이용하면 바로 위에서 설명한 Child process가 Parent process의 address space의 Copy를 진행하는 두 상황에 대해서,
Child process가 **현재 접근하려고 하는 Page에 대해서만 Copy를 진행**하고, 다른 Page에 대해서는 여전히 Parent process의 address space를 공유하면 되기 때문에 매우 효율적인 Memory Mangement가 가능하다는 것을 알 수 있습니다.

## 구현 계획

이제 CoW를 어떻게 구현할지 상세한 구현 계획에 대해 설명해보도록 하겠습니다.

### 1. Initial Sharing

CoW는 기존 `fork()` 시스템 콜에서 Parent process의 physical memory address space를 Child process에게 전부 복사하는 것이 아닌, 
처음엔 이를 전부 공유하다가 Child process의 실행 흐름이 바뀌거나 공유하고 있는 address space의 값이 변경될 때, 해당 address space에서 Child process가 접근하는 Page를 복사하게 됩니다.

따라서, 기존 `fork()` 시스템 콜에서 Parent process의 **page table**을 복사하고, **physical address space(전체 physical Page)**를 전부 복사하여, 해당 page table을 가리키는 **page directory**를 return하는 아래의 기존 `copyuvm()` 함수를 수정하여,

```c
int
fork(void)
{
...
...

  // Copy process state from proc.
  if((np->pgdir = copyuvm(curproc->pgdir, curproc->sz)) == 0){
  ...
```

Child process의 **page table entry**가 parent process의 **page table entry**가 가리키는 값을 가리키게 하여 parent process의 **physical address space(전체 physical Page)**를 공유하도록 하면 될 것입니다.

기존 `copyuvm()` 함수는 아래와 같습니다.

```c
pde_t*
copyuvm(pde_t *pgdir, uint sz)
{
  pde_t *d;
  pte_t *pte;
  uint pa, i, flags;
  char *mem;

  if((d = setupkvm()) == 0)
    return 0;
  for(i = 0; i < sz; i += PGSIZE){
    if((pte = walkpgdir(pgdir, (void *) i, 0)) == 0)
      panic("copyuvm: pte should exist");
    if(!(*pte & PTE_P))
      panic("copyuvm: page not present");
    pa = PTE_ADDR(*pte);
    flags = PTE_FLAGS(*pte);
    if((mem = kalloc()) == 0)
      goto bad;
    memmove(mem, (char*)P2V(pa), PGSIZE);
    if(mappages(d, (void*)i, PGSIZE, V2P(mem), flags) < 0) {
      kfree(mem);
      goto bad;
    }
  }
  return d;

bad:
  freevm(d);
  return 0;
}
```

어떤 부분을 수정해야할지 살펴보기 위해 해당 함수의 루틴을 순서대로 살펴보면, 

1. 

```c
  if((d = setupkvm()) == 0)
    return 0;
```

Child process가 가지게 될 **Page directory**를 `pde_t *d` 에 할당해줍니다. 

이전 과제였던 Project03에서는 thread끼리는 Page directory를 공유하였지만, CoW에서 parent process와 child process는 thread 관계가 아니기 때문에, 각각 Page directory를 가지므로 해당 부분은 수정할 필요가 없습니다.

1. 

```c
for(i = 0; i < sz; i += PGSIZE){
    if((pte = walkpgdir(pgdir, (void *) i, 0)) == 0)
      panic("copyuvm: pte should exist");
    if(!(*pte & PTE_P))
      panic("copyuvm: page not present");
```

argument로 받은 Parent process의 **Page directory**인 `pgdir` 과 할당된 **virtual memory의 크기인** `sz` 를 이용하여,
반복문을 통해 **Page의 크기를 나타내는** `PGSIZE` 를 더해가며 Parent process에게 할당된 모든 Page를 순회하며 해당 Page를 가리키는 **Page table entry를** `pte_t *pte` 에 `walkpgdir()` 함수를 통해 저장해주고, 해당 Page table entry가 가리키는 값이 존재하는지 두번째 `if` 조건을 통해 확인합니다. 

(3번째 인자인 `int alloc` 이 0이 아니면 새로운 page를 할당해주지만, 여기서는 0이기 때문에 page table entry가 없으면 0을 return하여 오류가 발생하기 때문에 page entry가 존재하지 않을 때는 신경쓰지 않아도 됩니다.)

1. 

```c
   	pa = PTE_ADDR(*pte);
    flags = PTE_FLAGS(*pte);
    if((mem = kalloc()) == 0)
      goto bad;
    memmove(mem, (char*)P2V(pa), PGSIZE);
    if(mappages(d, (void*)i, PGSIZE, V2P(mem), flags) < 0) {
      kfree(mem);
      goto bad;
    }
  }
  return d;
```

이어서 다시 반복문 내부를 살펴보면, 해당 내용이 이어지게 됩니다.

위에서 찾은 Page table entry인 `pte` 를 통해 `PTE_ADDR(*pte)` , `PTE_FLAGS(*pte)` 매크로 함수를 호출하여 `pa` , `flags` 에 각각 아래의 그림과 같이 **PPN(Physical Page Number)**와 **Page에 대한 flags**를 저장합니다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/b76bec44-4558-4c00-ad29-cf6138af8750/Untitled.png)

그리고, `char *mem` 에 `kalloc()` 을 통해 새로운 **physical page**를 가리키는 pointer를 할당하고, 
`mem` 이 가리키는 새롭게 할당된 page에 `memmove(mem, (char*)P2V(pa), PGSIZE)` 를 통해 위에서 구한 `pa` 의 page를 복사합니다.

이후, `mappages(d, (void*)i, PGSIZE, V2P(mem), flags)` 를 통해 위에서 할당한 **Page directory(`d`)**에 해당 page(`mem`)를 mapping해줍니다.

CoW 구현에서는 처음 `fork()` 시스템 콜 호출 시 Child process에게 Parent process의 page를 복사하여 할당하지 않기 때문에,

1. `mem` 변수에 `if((mem = kalloc()) == 0)`을 통해 새로운 **physical page**를 할당하는 과정을 삭제하고
2. `memmove(mem, (char*)P2V(pa), PGSIZE)`를 통해 해당 page를 복사하는 과정을 삭제하여
3. `mappages(d, (void*)i, PGSIZE, V2P(mem), flags)` 에 argument로 `V2P(mem)` 이 아닌 `pa` 를 바로 대입하여 **Parent process의 physical page를 바로 mapping 해주면** 될 것입니다.
4. 그리고 해당 page가 공유되다가 어떤 Process에서 해당 page를 접근하여 data를 변경하려고 하면, 
기존 `fork()` 콜과 유사하게 새로운 page를 복사하여 할당해줘야 합니다.

따라서, 공유된 page에서 Write 접근이 발생한 경우 **page fault**를 발생시킬 수 있도록 **해당 page의 Write 권한을 해제하는 코드를 추가하고, page fault를 처리하여 새로운 page를 복사하여 할당해주는 handler를 구현하여 trap에 추가**해줘야할 것입니다.

`*pte = *pte & (~PTE_W);`를 통해 해당 page table entry에 Write 권한을 해제해줄 수 있고, pagefault를 처리하는 함수에 대해서는 뒤의 **Make a copy** 부분에서 추가로 설명하도록 하겠습니다.

그리고, page table entry의 권한 변경 시 argument로 받은 Parent process의 pgdir을 CR3 레지스터에 다시 로드해줘야 하기 때문에, `lcr3(V2P(pgdir));` 코드를 추가할 것입니다.

그럼 이제 `fork()` 시스템 콜 호출 시 Parent process의 모든 physical page를 복사하는 것이 아니라 공유하게 되므로, 
CoW에서 **Child process가 새로운 실행 흐름을 가지거나 page의 data를 변경하기 전**의 상황에서 **Initial Sharing** 구현 계획을 끝낼 수 있습니다.

### 2. Make a copy

앞에서 설명한 **Initial Sharing**에서 ****`copyuvm()` ****함수를 수정하여 Parent process의 physical page를 전부 복사하지 않고 공유하는 기능을 구현하였습니다.

이제, 해당 physical page에 **page fault**가 발생하여 새로운 Page를 복사하여 할당받는 부분에 대한 구현 계획을 세워보도록 하겠습니다. 

기본 xv6에서는 `T_PGFLT` 를 처리하는 handler가 존재하지 않기 때문에, 해당 handler를 `CoW_handler()` 함수를 작성하여 구현하고, `trap.c` 에 `T_PGFLT` exception 발생 시 해당 함수를 호출할 수 있도록 할 것입니다.

그럼, `CoW_handler()` 함수가 수행할 동작과 함께 구현 계획을 세워보겠습니다.

1. 여러 process가 공유하는 page에서 page fault가 발생할 경우, user memory 복사본을 만들어야 합니다.
: 한 page에 몇개의 process가 접근하고 있는지에 대해 알기 위해, **페이지 참조 횟수**를 저장하는 변수와 이를 관리하는 함수들을 추가하고,
기존 `copyuvm()` 함수의 루틴을 참고하여, **Initial Sharing**에서 삭제한 `kalloc()` 함수의 호출과 `memmove(mem, (char*)P2V(pa), PGSIZE)` 함수의 호출 부분을 해당 handler에서 구현하여 user memory 복사본을 만들면 되겠다는 계획을 할 수 있습니다. 
2. N개의 프로세스가 페이지를 공유하고 있다면, 처음 (N-1)개의 프로세스가 trap될 때, 각각 별도의 페이지 복사본을 받아야 하고, 
마지막 프로세스는 페이지를 가리키는 유일한 프로세스가 되므로, trap 됐을 때 단순히 페이지의 읽기 전용 제한을 제거하고 원래 페이지를 사용한다.
: 처음 (N-1)개의 프로세스 까지는 위에서 설명한 것처럼 user memory 복사본을 만들어 각각 별도의 page를 가지도록 하고, 마지막 process의 경우는 page table entry의 `PTE_W` flags를 다시 설정해주어 읽기 전용 제한을 해제해주면 될 것입니다.
3. 각 프로세스의 페이지 테이블이 새로운 페이지를 가리키게 될 때, 페이지의 참조 횟수를 적절히 수정할 수 있어야 하며, 페이지 테이블 항목을 변경할 때마다 TLB를 flush해야한다.
: 위에서 페이지 참조 횟수를 읽고 적절히 수정하기 위해 과제 명세에서 요구하는 `incr_refc`, `decr_refc` , `get_refc` 함수를 구현할 것이고, TLB flush 또한 **Initial Sharing**에서 처럼 `lcr3()` 를 호출하여 처리해줄 것입니다.

추가적으로, CoW에서 `kfree()` 를 사용하여 해당 page를 해제하는 경우는 해당 page를 가리키는 process가 오직 하나인 경우만 가능합니다. 

따라서, `CoW_handler()` 함수의 구현 과정에서 수정하게 될 `kalloc.c` 파일의 몇몇 함수들과, page 할당과 관련된 `kfree()` 함수의 수정에 대한 자세한 내용은 **Implement** 파트에서 더욱 자세히 설명하도록 하겠습니다.

### 3. System Call

과제 명세에서 아래의 시스템 콜들을 구현해야 합니다. 해당 시스템 콜의 기능에 대해 설명하며 구현 계획을 함께 세워보도록 하겠습니다.

### `int countfp(void)`

시스템에 존재하는 **free page의 총 개수**를 반환합니다.

: xv6에서 free page는 `kalloc.c` 파일에서 아래 구조체를 통해 linked-list 형태로 구현됩니다.
따라서, `freelist` 배열을 순회하며 node의 개수를 파악하면 free page의 총 개수를 알 수 있을 것입니다.

```c
struct run {
  struct run *next;
};

struct {
  struct spinlock lock;
  int use_lock;
  struct run *freelist;
} kmem;
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/6a3b111c-bbec-4335-8804-baec5a229882/Untitled.png)

### `int countvp(void)`

현재 프로세스의 가상 주소 0에서부터 `struct proc`에 저장된 가상 주소 공간 크기까지의 가상 페이지 수를 세어야 합니다. (커널 주소 공간에 매핑된 페이지는 세지 않아도 됩니다)

: 가상 페이지의 수를 세기 위해 가상 주소 0에서부터 `myproc()->sz` 까지의 공간을 반복문을 통해 순회하며 가상 페이지에 할당된 page table entry의 수를 세는 코드를 작성하여 알 수 있을 것입니다. 

### `int countpp(void)`

현재 프로세스의 페이지 테이블을 탐색하고, 유효한 물리 주소가 할당된 page table entry의 수를 반환합니다.
(xv6에서는 demand paging을 사용하지 않으므로, countvp()의 결과와 동일해야 합니다.)

: 현재 프로세스에서 유효한 물리 주소가 할당된 page table entry의 수를 반환하기 위해, `countvp` 시스템 콜과 유사하게 가상 주소 0에서부터 `myproc()->sz` 까지의 공간을 반복문을 통해 순회하며 할당된 page table entry 수를 세는 코드를 작성하여 알 수 있을 것입니다.

하지만, `countvp` 와 다른 점은 물리 주소가 할당된 page table entry의 수를 세는 것이기 때문에 해당 page table entry의 `PTE_P` flag가 1인지 확인하는 코드가 필요합니다.
(xv6에서는 demand paging을 사용하지 않지만 demand paging를 사용하는 운영체제에서는, 가상 페이지와 해당 페이지에 대한 page table entry는 존재하더라도 물리 주소(physical page)는 할당되어 있지 않은 경우 `PTE_P` flag가 0이기 때문입니다.)

### `int countptp(void)`

프로세스 내부 페이지 테이블을 저장하는데 사용된 모든 페이지와 페이지 디렉토리에 사용된 페이지의 수를 반환합니다. user level의 PTE 매핑을 저장하는 페이지 테이블 뿐 아니라 커널 페이지 테이블 매핑을 저장
하는 페이지 테이블도 포함되어야 합니다.

: 먼저, 현재 프로세스의 `pgdir` 을 가져와서, 해당 `pgdir` 이 존재하는 경우 페이지 디렉토리에 사용된 페이지 수를 세기 위해 count에 1을 더해줍니다.

그리고 `pgdir` 이 존재하는 경우 반복문으로 0부터 page directory entry 개수를 가리키는 `NPDENTRIES` 까지 `pgdir` 을 indexing하여, 

1. 해당 page directory entry가 가리키는 page table이 존재하며,
2. 해당 page table이 사용되고 있는지 확인하기 위해 `PTE_P` flag가 1인지 확인된다면, 해당 page table의 개수를 세어주는 코드를 통해 ptp를 알 수 있을 것입니다.

시스템 콜의 자세한 구현 내용은 **Implement** 파트에서 더욱 자세히 설명하도록 하겠습니다.

# Implement

(앞으로 나올 아래의 설명들에서 주석이 pdf에 짤려서 제출한 코드와 주석 내용은 동일하지만 위치를 수정한 부분이 많이 존재합니다.)

## 1. Page 참조 횟수(`refc`) 구현

1. page를 해제하기 위해 여러 프로세스들이 해당 page를 공유하고 있는지 확인하고,
2. page fault handler에서 새로운 page 복사본을 할당하거나 flag만 변경시키는 등 적절한 동작을 하기 위해

각 page의 참조 횟수를 저장하고 관리하는 함수의 구현이 필요합니다. 

page 참조 횟수에 대한 구현은, **free page**를 관리하고 page 할당과 해제를 하는 함수인 `kalloc` 과 `kfree` 가 존재하는 `kalloc.c` 파일 내에 구현하였습니다.

### `struct refc`

```c
struct {
  struct spinlock lock;
  int use_lock;
  uint refc_arr[PHYSTOP / PGSIZE];  
  // PHYSTOP : Physical memory 범위 , PGSIZE : Physical page 크기
} refc;
```

모든 physical page의 참조 횟수를 index를 통해 접근하여 저장하는 배열 `refc_arr`와, 
각 page의 참조 횟수를 mutual 하게 접근할 수 있도록, locking 구현에 사용되는 `struct spinlock lock` 과 `int use_lock`을 멤버로 가지는 `refc` 구조체를 구현하였습니다.

해당 배열의 크기를 physical page 개수와 동일하게 하기 위해, **Physical memory**의 범위를 나타내는 `PHYSTOP` 을 **Page 크기**를 나타내는 `PGSIZE` 로 나누어서 배열의 크기를 정해주었습니다.

각각의 index는 서로 다른 physical page를 가리키게 될 것이므로, index를 통해 원하는 physical page의 참조 횟수를 알 수 있을 것입니다.

locking은 기존 `kmem` 구조체의 locking을 참고하여 구현하였고, `kinit1` 함수와 `kinit2` 함수에서 `use_lock` 값을 초기화하는 것도 참고하여 동일하게 구현하였습니다.

### `kinit1`, `kinit2`

```c
void
kinit1(void *vstart, void *vend)
{
  initlock(&kmem.lock, "kmem");
  initlock(&refc.lock, "refc"); // refc locking 추가
  kmem.use_lock = 0;
  refc.use_lock = 0; // refc locking 추가
  freerange(vstart, vend);
}

void
kinit2(void *vstart, void *vend)
{
  freerange(vstart, vend);
  kmem.use_lock = 1;
  refc.use_lock = 1; // refc locking 추가
}
```

처음에, `int use_lock` 을 사용하지 않고 `struct ptable` 에서 처럼 `struct spinlock lock` 만을 사용하여 locking을 구현하려고 했는데, 계속 아래와 같이 부팅이 멈추는 현상이 발생하였습니다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/f9a4af25-071d-462f-b1c3-8f35bf9b57c9/Untitled.png)

그래서, `kmem` 을 참고하여 `refc` 에서도 완전히 동일한 방법으로 `use_lock` 을 locking에 추가적으로 사용하니 해당 문제가 해결되었습니다.

이 과정에 대해서는 **Trouble Shooting**파트에서 조금 더 자세히 설명해보도록 하겠습니다.

### `freerange`

```c
void
freerange(void *vstart, void *vend)
{
  char *p;
  p = (char*)PGROUNDUP((uint)vstart);
  for(; p + PGSIZE <= (char*)vend; p += PGSIZE){
    refc.refc_arr[V2P(p) / PGSIZE] = 0; 
    // p에 대해서만 refc_arr을 0으로 초기화, 
    // freerange 호출 시에는 use_lock이 0이므로 locking 해줄 필요 X
    kfree(p);
  }
}
```

그리고 부팅 과정 중 `kinit1` 과 `kinit2` 함수 내부에서 사용 가능한 free page의 범위를 argument로 넘겨주며 호출하는 `freerange` 함수에서 위와 같이 사용 가능한 free page의 참조 횟수를 0으로 초기화 해주는 코드를 추가하였습니다.

### `incr_refc`

```c
void 
incr_refc(uint pa)
{
  if(refc.use_lock)
    acquire(&refc.lock);
  
  refc.refc_arr[pa / PGSIZE]++;
  
  if(refc.use_lock)
    release(&refc.lock);
}
```

`kmem` 의 locking 방법과 동일하게 `refc` 에도 동일한 locking을 사용하여 `refc_arr` 의 값을 mutual 하게 접근할 수 있도록 구현하였습니다.

argument로 받은 physical address(page number)인 `pa`를 `PGSIZE` 로 나누어 해당 page의 index를 구하고, 해당 index가 가리키는 page의 참조 횟수를 1 증가시킨 후 lock을 풀어주도록 구현하였습니다.

### `decr_refc`

```c
void 
decr_refc(uint pa)
{
  if(refc.use_lock)
    acquire(&refc.lock);
  
  refc.refc_arr[pa / PGSIZE]--;
  
  if(refc.use_lock)
    release(&refc.lock);
}
```

바로 앞에서 설명한 `incr_refc` 와 완전히 동일한 실행 루틴을 가지며, 페이지 참조 횟수를 감소시키도록 구현하였습니다.

### `get_refc`

```c
int 
get_refc(uint pa)
{
  if(refc.use_lock)
    acquire(&refc.lock);
  
  int refc_ = refc.refc_arr[pa / PGSIZE];
  
  if(refc.use_lock)
    release(&refc.lock);

  return refc_;
}
```

마찬가지로 바로 앞에서 설명한 함수들과 완전히 동일한 실행 루틴을 가지며, `pa`의 page 참조 횟수를 `refc` 에 저장하고 lock을 해제한 후 return 하도록 구현하였습니다.

## 2. Initial Sharing

### `copyuvm` (vm.c)

```c
pde_t*
copyuvm(pde_t *pgdir, uint sz)
{
  pde_t *d;
  pte_t *pte;
  uint pa, i, flags;
  // char *mem;

  if((d = setupkvm()) == 0)
    return 0;
  for(i = 0; i < sz; i += PGSIZE){
    if((pte = walkpgdir(pgdir, (void *) i, 0)) == 0)
      panic("copyuvm: pte should exist");
    if(!(*pte & PTE_P))
      panic("copyuvm: page not present");

    *pte = *pte & (~PTE_W); 
    // Writeable flag를 disable 
    // (PTE_W의 bit를 반전시켜서 and 연산으로 Writeable bit만 0으로 설정)
    pa = PTE_ADDR(*pte);
    flags = PTE_FLAGS(*pte);
    
    // Child process는 새로운 page를 복사하여 할당받지 않기 때문에, 아래의 기존 코드 주석 처리
    // if((mem = kalloc()) == 0)
    //   goto bad;
    // memmove(mem, (char*)P2V(pa), PGSIZE);
    // if(mappages(d, (void*)i, PGSIZE, V2P(mem), flags) < 0) {
    //   kfree(mem);
    //   goto bad;
    // }

    if(mappages(d, (void*)i, PGSIZE, pa, flags) < 0){ 
      // pa는 이미 physical address이기 때문에 V2P(pa)로 argument 전달할 필요 X
      // kfree((char*)pa); // kalloc을 여기서 해주지 않기 때문에 kfree를 해줄 필요 X
      goto bad;
    }

    incr_refc(pa);  // copyuvm을 통해 page를 공유하였다면, 해당 page에 대한 참조 횟수를 증가
  }

  lcr3(V2P(pgdir)); 
  // Parent process의 page table entry의 flag가 변경되었기 때문에
  // CR3 레지스터에 새로운 pgdir을 업데이트시켜줌
  return d;

bad:
  freevm(d);
  return 0;
}
```

**Design** 파트에서 세웠던 구현 계획과 같이, 

1. `pte` 에서 `pa` 와 `flags` 를 추출하기 전, 
공유 중인 page에 Write 접근 발생 시 page fault를 발생시키기 위해, `*pte = *pte & (~PTE_W);` 코드를 추가하여 해당 page table entry의 Writable flag를 해제해주었습니다.
2. Child process가 새로운 page(`mem`)를 `kalloc()` 을 통해 할당받지 않고 Parent process의 page를 공유할 수 있도록, 
기존 `kalloc()` 을 통한 `mem` 할당 부분과, `mem` 에 parent process의 page인 `pa` 를 복사하는 `memmove(mem, (char*)P2V(pa), PGSIZE);` 및, page directory mapping 부분을 주석처리 하였습니다.
3. 위의 루틴에 따라 새로운 page를 `mem` 을 통해 할당 받지 않고 바로 parent process의 page인 `pa` 를 Child process의 page directory인 `d` 에 할당하여 공유할 수 있도록, 
`mappages(d, (void*)i, PGSIZE, pa, flags)` 코드를 추가하였습니다.
4. 같은 page를 공유하는 process가 추가될 때마다 해당 page의 참조 횟수를 증가시켜야 하기 때문에,
`incr_refc(pa);` 코드를 통해 해당 page의 참조 횟수를 증가시켰습니다.
(해당 함수는 `kalloc.c` 에 구현되어 있고, 바로 뒤의 **Make a copy**부분에서 설명하도록 하겠습니다.)
5. Parent process의 page table entry의 flag가 1.에서 Writable flag를 해제하는 코드에 의해 변경되었기 때문에, `lcr3(V2P(pgdir));` 함수를 호출하여 TLB 항목들을 flush 하고 다시 업데이트 해주었습니다.

## 3. Make a copy

### `CoW_handler` (vm.c)

```c
void 
CoW_handler(void)
{
  uint va = rcr2(); // page fault가 발생한 가상 주소를 저장 (CR2 레지스터에 저장되어 있음)
  if(va >= KERNBASE){ 
  // page fault가 발생한 가상 주소가 잘못된 범위에 속해 있는지 확인 
  // (uint는 unsigned 이므로 < 0 인 경우도 >= KERNBASE  조건으로 확인 가능)
    panic("invalid virtual address");
  }

  pte_t *pte;

  if((pte = walkpgdir(myproc()->pgdir, (void*)va, 0)) == 0){ 
  // page fault가 발생한 가상 주소에 대한 page table entry를 pte에 저장
      panic("address should exist");
  }

  uint pa = PTE_ADDR(*pte); // pte에서 physical page number를 저장

  if(get_refc(pa) > 1){ 
  // 참조 횟수가 1보다 큰 경우(처음 (N-1)개의 process에서 page fault 발생)
    // 기존 copyuvm() 루틴과 동일하게 새로운 page를 할당하여 기존 page를 복사하는 과정 진행
    char *mem;
    if((mem = kalloc()) == 0){ // 새로운 page를 mem에 할당
      panic("fail in kalloc");
    }

    memmove(mem, (char*)P2V(pa), PGSIZE); 
    // 할당한 page(mem)에 기존에 공유하던 page를 복사하여 mapping시킴
    memset(pte, 0, PGSIZE);
    
    // memset(pte, 0, PGSIZE); // page의 복사본을 가져오므로 초기화할 필요 X
    *pte = V2P(mem) | PTE_P | PTE_W | PTE_U; 
    // page table entry를 새로 할당받고 복사한 mem으로 update하고, flag를 설정
    // walkpgdir의 flag 설정을 참고(새로운 page를 할당하기 때문에)
    decr_refc(pa); 
    // 기존에 공유하던 page를 더이상 사용하지 않기 때문에 page 참조 횟수 감소
  }
  
  else if(get_refc(pa) == 1){ // 참조 횟수가 1인 경우(마지막 process)
    *pte = *pte | PTE_W; 
    // page fault가 발생한 page table entry를 공유하지 않고 혼자 사용하기 때문에, 
    // Writeable flag만 다시 1으로 설정
  }
  lcr3(V2P(myproc()->pgdir)); 
  // page table entry 변경으로 인해, TLB flush 후 CR3 레지스터 값 업데이트
}
```

N개의 process가 공유하고 있는 page에서 page fault가 발생시,

1. 처음(N-1)개의 프로세스에게는 새로운 page를 복사하여 할당해주며 해당 page의 참조 횟수를 감소시키고,
2. 마지막 프로세스(page 참조 횟수가 1인 경우로 확인 가능)에게는 page의 flag만 변경

해주는 page fault handler 함수를 위와 같이 구현하였습니다. 

기존 `copyuvm` 의 루틴을 대부분 참고하여 구현하였고, 추가적으로 flag 설정은 `walkpgdir`에서 argument인 `alloc` 이 1일 때 새로운 page를 할당해주는 것을 참고하였습니다. 

(`walkpgdir` 과 달리 `memmove` 를 통해 기존 page의 복사본을 가져오는 것이기 때문에, page 값을 초기화하는 `memset(pte, 0, PGSIZE);` 은 작성할 필요가 없습니다.)

주석을 통해 순차적인 해당 page fault handler의 실행 루틴을 더욱 이해하기 쉽도록 작성하였습니다.

### `trap.c`

```c
void
trap(struct trapframe *tf)
{
...
  switch(tf->trapno){
  ...
  case T_PGFLT:   // pagefault 발생 시 handler가 호출되도록 case 추가
    CoW_handler();
    break;
...
```

위에서 구현한 page fault handler인 `CoW_handler` 를 page fault trap인 `T_PGFLT` 이 발생시 호출될 수 있도록 `trap.c` 파일에 위와 같이 코드를 추가하였습니다.

### `kalloc` (kalloc.c)

```c
char*
kalloc(void)
{
  struct run *r;

  if(kmem.use_lock)
    acquire(&kmem.lock);
  if(refc.use_lock)
    acquire(&refc.lock);

  r = kmem.freelist;

  if(r){
    kmem.freelist = r->next;
    refc.refc_arr[V2P(r) / PGSIZE] = 1; 
    // 새로 page가 할당될 때 해당 page 참조 횟수를 1으로 설정
  }

  if(kmem.use_lock)
    release(&kmem.lock);
  if(refc.use_lock)
    release(&refc.lock);

  return (char*)r;
}
```

해당 함수는 새로운 physical page를 할당해주는 동작을 합니다.

기존 xv6에서는 `fork` 시스템 콜 호출 시 내부의 `copyuvm` 함수 내에서 바로 해당 함수를 호출하여 새로운 page를 만들었지만, CoW 에서는 해당 함수가 `CoW_handler` 를 통해서만 공유하고 있던 page에 Write 접근이 발생할 경우에만 새로운 page 복사본을 할당해주기 위해 호출됩니다.

CoW에서 기존 xv6와 달리 `kalloc` 이 어떤 루틴에서 호출되는지는 달라지지만, 해당 함수 자체의 동작은 동일하기 때문에 함수의 루틴을 수정한 부분은 없습니다.

따라서, `kalloc` 을 통해 page가 새로 할당될 때, 해당 page의 참조 횟수만 1으로 설정해주는 코드와 locking코드만 `kmem` 의 locking 방식과 동일하게 추가해주었습니다.

### `kfree` (kalloc.c)

```c
void
kfree(char *v)
{
  struct run *r;

  if((uint)v % PGSIZE || v < end || V2P(v) >= PHYSTOP)
    panic("kfree");

  if(kmem.use_lock)
    acquire(&kmem.lock);
  r = (struct run*)v;
  
  if(get_refc(V2P(v)) == 0 || get_refc(V2P(v)) == 1){
  if(get_refc(V2P(v)) == 1)
    decr_refc(V2P(v));
  // Fill with junk to catch dangling refs.
  memset(v, 1, PGSIZE);
  r->next = kmem.freelist;
  kmem.freelist = r;
  }

  else if(get_refc(V2P(v)) > 1){
    decr_refc(V2P(v));
  }

  if(kmem.use_lock)
    release(&kmem.lock);
}
```

**Design** 파트의 마지막 부분에서 짧게 설명했듯이, 기존 xv6와 달리 CoW 구현에서는 어떤 page의 할당을 해제하려고 할 때, 해당 page를 공유하고 있는 process가 오직 하나인 경우만 해당 page를 할당할 수 있습니다.

따라서, 기존 xv6에서처럼 `kfree` 함수에서 아무 조건 없이 argument로 받은 page(`v`)를 
`memset(v, 1, PGSIZE);` 을 통해 free page로 해제하지 않고, 해당 page가 여러 process 사이에 공유되고 있는지 확인하는 과정이 필요합니다.

해당 과정은, 위에서 정의한 `get_refc` 함수를 통해 해당 page의 참조 횟수를 확인하며 구현할 수 있습니다. 

1. 해당 page의 참조 횟수가 0이거나 1인 경우, 해당 page를 공유하고 있는 process가 없거나 오직 하나인 경우이기 때문에 기존 `kfree` 의 루틴과 동일하게 해당 page를 free page로 해제해주었습니다.
그리고, page 참조 횟수가 1인 경우는 `decr_refc` 를 통해 참조 횟수를 1 감소시켜 주었습니다.
(처음에는 page의 참조 횟수가 1인 경우만 생각했다가, 계속 xv6 재부팅이 되는 문제가 발생하였습니다. 이를 **Trouble Shooting**파트에서 조금 더 자세히 설명해보도록 하겠습니다.)

2. 해당 page의 참조 횟수가 1보다 큰 경우, 해당 page를 공유하고 있는 process가 둘 이상인 경우이기 때문에 기존 `kfree` 의 루틴과 동일하게 해당 page를 free page로 해제하면 공유중인 다른 process가 접근할 수 없게 되는 문제가 생깁니다.
따라서, `decr_refc` 를 통해 참조 횟수만 1 감소시켜 주고 free page로 해제해주는 기존 코드는 해당 조건에서는 삭제하였습니다.

## 4. System call 구현

### `countfp` (kalloc.c)

```c
int 
countfp(void)
{
  int count = 0;
  if(kmem.use_lock)
    acquire(&kmem.lock);

  for(struct run *fp = kmem.freelist; fp != 0; fp = fp->next){
    count++;
  }
  
  if(kmem.use_lock)
    release(&kmem.lock);

  return count;
}
```

**Design** 파트의 구현 계획에 따라 시스템에 존재하는 free page의 총 개수를 반환하는 시스템 콜을 구현하기 위해,
`kmem` 구조체의 `freelist` 멤버를 순회하며 free page를 가리키는 `fp->next` 가 존재하는 경우 `count` 를 1씩 증가시켜주면서, free page의 총 개수를 세어주는 방식으로 구현하였습니다.

`kmem` 구조체의 멤버를 순회하고, locking을 사용하기 때문에 다른 시스템 콜과 달리 `kalloc.c` 파일에 구현해두었습니다.

아래의 System call들은 전부 `struct proc` 구조체나 `walkpgdir` 함수 사용하기 때문에 `vm.c` 파일 내부에 구현해두었습니다.

### `countvp` (vm.c)

```c
int
countvp(void)
{
  int count = 0;
  pte_t *pte;

  for(uint va = 0; va < myproc()->sz; va += PGSIZE){  
    // 전체 virtual address 공간(KERNBASE)가 아닌 
    // process가 현재 사용하는 virtual address 까지만 순회하기 위해 myproc()->sz 까지만 순회
    if((pte = walkpgdir(myproc()->pgdir, (void *)va, 0)) == 0)
      continue;
    count++;
  }

  return count;

  // uint va_range = PGROUNDUP(myproc()->sz);
  // return (va_range / PGSIZE);
}
```

**Design** 파트의 구현 계획에 따라 현재 프로세스의 가상 주소 0에서부터 `struct proc`에 저장된 가상 주소 공간 크기까지의 가상 페이지 수를 세기 위해,

가상 주소 0에서부터 `myproc()->sz` 까지의 공간을 반복문을 통해 순회하며 가상 페이지에 할당된 page table entry의 수를 세는 코드를 작성하였습니다. 

page table entry는 `walkpgdir` 함수를 통해 가져왔고, 해당 가상 주소에 mapping된 page table entry가 존재하는 경우 `count` 를 1씩 증가시켜주면서 가상 페이지의 수를 세어주었습니다.

사실 가상 주소 공간은 물리 주소 공간과 달리 contiguous하게 0부터 `myproc()->sz` 까지 연속적으로 존재하기 떄문에, 아래에 주석친 코드를 통해 더욱 간단하게 바로 가상 페이지의 수를 구할 수 있습니다.
(`PGROUNDUP`으로 page가 정확하게 계산될 수 있도록 하였고, `PGSIZE` 로 나누어 page 개수를 구하였습니다.)

하지만, 과제 명세에서 가상 주소 0에서부터 세어야 한다는 조건을 더욱 가시적으로 확인할 수 있도록 반복문을 통한 코드가 실행되도록 하였습니다.

### `countpp` (vm.c)

```c
int
countpp(void)
{
  int count = 0;
  pte_t *pte;

  for(uint va = 0; va < myproc()->sz; va += PGSIZE){  
    // 전체 virtual address 공간(KERNBASE)가 아닌 process가 현재 사용하는 virtual address 까지만 순회하기 위해 myproc()->sz 까지만 순회
    if((pte = walkpgdir(myproc()->pgdir, (void *)va, 0)) == 0)
      continue;
    if(!(*pte & PTE_P))
      continue;
    count++;
  }

  return count;
}
```

**Design** 파트의 구현 계획에 따라 현재 프로세스의 페이지 테이블을 탐색하고, 유효한 물리 주소가 할당된 page table entry의 수를 반환하기 위해,

`countvp` 시스템 콜과 거의 유사하지만 하나 추가된 부분은, 
가상 주소 0에서부터 `myproc()->sz` 까지의 공간을 반복문을 통해 순회하며 가상 페이지에 할당된 page table entry가 존재하면서 동시에 해당 entry가 실제로 할당된 physical page를 가리키는지 확인하기 위한 조건을 `if(!(*pte & PTE_P))` 으로 추가하였습니다.

xv6에서는 demand paging을 사용하지 않지만 demand paging를 사용하는 운영체제에서는, 가상 페이지와 해당 페이지에 대한 page table entry는 존재하더라도 물리 주소(physical page)는 할당되어 있지 않은 경우 `PTE_P` flag가 0이기 때문입니다.

따라서, page table entry가 존재하고, `PTE_P` flag가 1인 경우만 `count` 를 증가시켜 세어주었습니다.

### `countptp` (vm.c)

```c
int
countptp(void)
{
  int count = 0;
  pde_t *pgdir = myproc()->pgdir;

  if(*pgdir & PTE_P){
    count++;  // page directory에 사용된 페이지도 count
    for(int i = 0; i < NPDENTRIES; i++){
      if(pgdir[i] & PTE_P){
        count++;
      }
    }
  }

  return count;
}
```

**Design** 파트의 구현 계획에 따라 프로세스 내부 페이지 테이블을 저장하는데 사용된 모든 페이지와 페이지 디렉토리에 사용된 페이지의 수를 반환하기 위해,

먼저, 현재 프로세스의 `pgdir` 을 가져와서, 해당 `pgdir` 이 존재하는 경우 페이지 디렉토리에 사용된 페이지 수를 세기 위해 count에 1을 더해줍니다.

그리고 `pgdir` 이 존재하는 경우 반복문으로 0부터 page directory entry 개수를 가리키는 `NPDENTRIES` 까지 `pgdir` 을 indexing하여, 

1. 해당 page directory entry가 가리키는 page table이 존재하며, 
2. 해당 page table이 사용되고 있는지 확인하기 위해 `PTE_P` flag가 1인지 확인된다면, `count` 를 증가

시켜 줌으로써 ptp를 세어주었습니다.

아래는 이전 Project와 같이 system call을 등록하는 코드를 담고 있는 파일들의 내용입니다.

### `syscall.c`

```c
...
extern int sys_countfp(void);
extern int sys_countvp(void);
extern int sys_countpp(void);
extern int sys_countptp(void);

static int (*syscalls[])(void) = {
...
[SYS_countfp] sys_countfp,
[SYS_countvp] sys_countvp,
[SYS_countpp] sys_countpp,
[SYS_countptp] sys_countptp,
};
...
```

### `syscall.h`

```c
...
#define SYS_countfp 22
#define SYS_countvp 23
#define SYS_countpp 24
#define SYS_countptp 25
```

### `usys.S`

```c
...
SYSCALL(countfp)
SYSCALL(countvp)
SYSCALL(countpp)
SYSCALL(countptp)
```

## 5. 선언 및 Makefile

### `user.h`

```cpp
...
int countfp(void);
int countvp(void);
int countpp(void);
int countptp(void);
...
```

test 프로그램에서 등록한 system call을 사용할 수 있도록 `user.h` 에 시스템 콜들을 선언하였습니다.

### `defs.h`

```cpp
...
// kalloc.c
...
void            incr_refc(uint);
void            decr_refc(uint);
int             get_refc(uint);
int             countfp(void);
...
```

새롭게 정의한 page fault handler 함수와, page 참조 횟수를 관리하는 함수들을 선언하였습니다.

### `Makefile`

```makefile
...
UPROGS=\
	...
	_test0\
	_test1\
	_test2\
	_test3\
...

EXTRA=\
	...
	printf.c umalloc.c test0.c test1.c test2.c test3.c\
	...
```

test를 위한 `test0`, `test1`, `test2`, `test3` 프로그램을 빌드할 수 있도록 추가하였습니다.

# Result

`xv6-public` 폴더 내에서 `make` → `make fs.img` → `./bootxv6.sh` 순서대로 실행하면 xv6 실행이 가능합니다.

각 test의 결과가 과제 테스트 예시와 동일하게 출력되고 있음을 통해 CoW 구현이 성공적으로 이루어졌음을 알 수 있습니다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/f0e25d09-2ba0-409b-a333-5e5f66da90e3/Untitled.png)

추가적으로, `test0` 의 결과를 더욱 자세히 파악해보기 위해 아래와 같이 `test0.c` 에서 `sbrk(4096);` 으로 1개의 page를 할당한 이후 어떻게 바뀌는지 확인해보았습니다. 

```c
printf(1, "before fp : %d\n\n", numfp);
printf(1, "before vp : %d\n\n", numvp);
printf(1, "before pp : %d\n\n", numpp);
printf(1, "before ptp : %d\n\n", numptp);

sbrk(4096);
...

printf(1, "after fp : %d\n\n", numfpa);
printf(1, "after vp : %d\n\n", numvpa);
printf(1, "after pp : %d\n\n", numppa);
printf(1, "after ptp : %d\n\n", numptpa);
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/6294a4ba-caf7-48c5-9420-3c6b8d78a326/Untitled.png)

실행 결과 `sbrk(4096);` 으로 1개의 page를 할당받은 이후(`PGSIZE` = 4096 이므로), 
**free page**의 개수는 1개가 감소하고, process에게 할당된 **virtual page**와 **physical page**는 1개씩 늘어난 것을 확인할 수 있었습니다.

**virtual page**와 **physical page**는 위에서 설명했듯이 xv6에서는 demand paging을 사용하지 않기 때문에 두 값이 동일한 것을 확인할 수 있었습니다.

그리고 **page directory와 page table을 저장하는데 사용된 page**는 1개의 page만 추가로 할당한 경우이기 때문에, page table 자체가 추가되지 않아서 `sbrk(4096);` 전후 동일한 것을 확인할 수 있습니다.

# Trouble Shooting

### 1.  `struct refc` 의 `use_lock` 선언

처음 `struct refc` 를 구현할 때, `kmem` 과 달리 `int use_lock` 멤버를 추가하지 않고, 바로 locking을 사용하였는데, 이 경우 `get_refc` 에서 lock을 걸면 아래처럼 부팅이 되지 않는 문제가 발생하였습니다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/f9a4af25-071d-462f-b1c3-8f35bf9b57c9/Untitled.png)

그러던 중, 같은 `kalloc.c` 파일에서 locking을 사용하는 `kmem` 을 참고하여 `int use_lock` 멤버를 추가하고, `kmem` 과 완전히 동일하게 `kinit1` 함수와 `kinit2` 함수에서 `refc.use_lock` 의 값을 세팅해주니 부팅이 되지 않던 문제가 해결되었습니다.

우연히 해결한 문제이지만, 이해를 위해 분석해본 결과 xv6의 부팅 과정에서 메모리가 할당되는 과정에서 여러 함수들이 `refc` 에 접근하고 lock을 획득하려고 합니다.

그런데, 부팅 과정에서 처음 호출되는 `kinit1` 에서 `refc.use_lock` 을 0으로 세팅해주지 않은 상태에서 여러 함수에서 `refc` 를 참조하며 `lock` 을 획득하려고 하면 부팅 과정에서 **deadlock**이 발생합니다.

그래서 부팅이 멈추는 현상이 발생하였던 것이고, 이를 해결하기 위해 처음에 `kinit1` 에서 `refc.use_lock` 을 0으로 세팅해주고, `kmem` 의 locking과 동일하게 `refc` 의 lock을 얻으려고 할 때, 아래와 같이 `use_lock` 이 1으로 세팅되어 있을 때만 lock을 획득하는 코드가 필요했던 것입니다.

```c
if(refc.use_lock)
	acquire(&refc.lock);
  
...
...

if(refc.use_lock)
  release(&refc.lock);
```

부팅 과정이 거의 마무리되고 `kinit2` 함수를 호출하게 될 때, 마지막에 `refc.use_lock` 을 다시 1으로 세팅해줌으로써 부팅 이후 `refc` 에 접근할 때는 정상적인 locking이 진행되도록 구현하면 해당 문제가 해결된다는 것을 이해할 수 있었습니다.

참고로 아래는 `kinit` 함수들이 부팅될 때 순서대로 호출되는 것을 확인할 수 있는 `main.c` 파일의 내용입니다.

```c
int
main(void)
{
  kinit1(end, P2V(4*1024*1024)); // phys page allocator
  ...
  kinit2(P2V(4*1024*1024), P2V(PHYSTOP)); // must come after startothers()
  ...
}
```

### 2. `kfree` 함수 구현에서의 무한 재부팅

처음 `kfree` 를 수정하기 위해 과제 명세를 이해하고 구현하는 과정에서, 

free page로 해제하려고 하는 page를 참조하고 있는 process가 1개인 경우에만 해당 page를 해제할 수 있다는 것만 이해하고, 

해당 page를 참조하고 있는 process가 없는 경우(참조 횟수가 0인 경우)는 신경써주지 않아서 아래처럼 코드를 작성하였습니다.

```c
void
kfree(char *v)
{
	...
  if(get_refc(V2P(v)) == 1){
    decr_refc(V2P(v));
  // Fill with junk to catch dangling refs.
  memset(v, 1, PGSIZE);
  r->next = kmem.freelist;
  kmem.freelist = r;
  }

  else if(get_refc(V2P(v)) > 1){
    decr_refc(V2P(v));
  }
  ...
}
```

그러나, 이렇게 구현하게 될 경우 계속 부팅 과정에서 부팅이 반복되는 무한 재부팅이 발생하였습니다.

문제의 원인을 파악해보던 결과 부팅 과정에서 page를 할당하고 해제하는 과정에서 해당 page를 참조 하는 process가 존재하지 않을 때는 해제를 해주어야 하는데 이 과정을 생각하지 못했던 것을 깨닫게 되었습니다.

이후 page의 참조 횟수가 0인 경우도 `kfree` 에서 free page로 해제할 수 있도록 **Implement** 파트의 구현과 같이 수정한 결과 부팅이 정상적으로 이루어지는 것을 확인할 수 있었습니다.