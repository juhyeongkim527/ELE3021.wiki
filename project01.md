# Introduce 

**Project 01** 에서는 **xv6** Operating Systems 에서 **system call**에 대해 더 자세히 이해하기 위해, parent process의 parent process인 grandparent process를 출력하는 `getgpid()` 시스템 콜을 구현하는 것을 목표로 합니다. 

해당 `getgpid()` 시스템 콜은 유저 프로그램에서 사용될 수 있어야 합니다.   

유저 프로그램에서 사용이 가능하도록 우리가 구현한 시스템 콜이 동작을 확인하기 위해 구현할 유저 프로그램의 이름은 **"project01"** 이며, 유저 프로그램은 과제를 수행한 사람의 학번, 프로세스의 id(pid), 조부모 프로세스의 id(gpid)를 출력합니다. 아래는, 유저 프로그램 **"project01"** 을 실행한 예시 결과입니다.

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

다음에 이어질 Wiki의 목차에 대해 간단히 설명하고 넘어가도록 하겠습니다.

먼저 **Design** 파트에서는, 이번 프로젝트에서 유저 프로그램을 구현하기 위해 앞에서 설명했던 조건에 대해 어떻게 해당 `getgpid()` 시스템 콜을 구현할 것이고, 이 시스템 콜을 어떻게 유저 프로그램에서 사용할 수 있을지에 대한 구현 계획에 대해 설명하도록 하겠습니다.

다음으로 **Implement** 파트에서는 Design 파트에서 설명한 구현 계획을 바탕으로 `getgpid()` 함수를 어떻게 구현하였는지에 대한 전체적인 설명과 이 과정에서 **xv6** 내부의 파일들이





