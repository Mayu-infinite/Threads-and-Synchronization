# Threads & Synchronization (xv6)

This README provides a structured guide for implementing all four parts (A–D) of the xv6 assignment. Use it as a reference and checklist while coding, testing, and debugging.

---

## Overview

### **Part A — waitpid syscall**
Add a system call that allows a parent to wait for a specific child process.

### **Part B — Kernel Barrier**
Implement a barrier synchronization primitive inside the kernel.

### **Part C — User-Level Threads**
Create a threading library in user space (minimal kernel support only if necessary).

### **Part D — User-Space Spinlocks**
Implement spinlocks entirely in user mode using atomic operations.

---

# Part A — `waitpid`

### **API**
```c
int waitpid(int pid, int *status, int options);
```

### **Behavior**
- Block until the specified child (`pid`) exits.
- Return the PID of that child.
- Return `-1` if no such child exists.

### **Files to Modify**
- `syscall.h`, `syscall.c` — syscall number + table entry  
- `sysproc.c` — add `sys_waitpid()`  
- `proc.c`, `proc.h` — implement/extend `waitpid()`  
- `user.h`, `ulib.c` — user-space wrapper  
- `defs.h` — prototypes  

### **Edge Cases**
- Invalid PID.
- Process has no such child.
- Proper synchronization with process states (running → zombie → freed).

### **Test**
`t_waitpid`: create multiple children, wait for a specific PID, verify returned PID and status.

---

# Part B — Kernel Barrier

### **API**
```c
void barrier_init(struct barrier *b, int count);
void barrier_check(struct barrier *b);
```

### **Behavior**
- `barrier_check` blocks until `count` participants arrive.
- Once all arrive, release them simultaneously.

### **Files to Modify**
- Add `barrier.c`, `barrier.h`  
- Update `Makefile` to compile barrier code  

### **Semantics**
- Protect barrier state with a lock.
- Use `sleep`/`wakeup` for blocking and release.
- Single-use or reusable behavior must be clearly defined in comments.

### **Test**
`t_barrier`: verify processes/threads wait correctly and are released together.

---

# Part C — User-Level Threads

### **API**
```c
int thread_create(thread_t *tid, void (*start_func)(void*), void *arg);
void thread_exit(void *retval);
int thread_join(thread_t tid, void **retval);
```

### **Implementation**
Prefer a fully user-level implementation:
- Allocate independent stacks.
- Create threads using clone-like semantics or shared-memory fork (if available).

### **Files to Modify**
- `ulib.c` — thread creation, exit, join  
- `user.h` — typedefs + prototypes  

(If kernel support needed: `proc.c`, `proc.h`, `syscall.*`, `sysproc.c`.)

### **Semantics**
- Threads must share address space & file descriptors.
- Ensure stack alignment and non-overlap.
- `thread_join` must retrieve return values.
- `thread_exit` must cleanly free resources.

### **Test**
`t_threads`: shared counter incremented by multiple threads.

---

# Part D — User-Space Spinlocks

### **API**
```c
void uspin_init(uspinlock_t *lk);
void uspin_lock(uspinlock_t *lk);
void uspin_unlock(uspinlock_t *lk);
```

### **Semantics**
- Implement using atomic `xchg` or inline assembly.
- Busy-wait purely in user space.
- Add memory barriers as needed.

### **Files to Modify**
- Add `uspin.c` (or extend `ulib.c`)  
- Update `user.h`

### **Test**
`t_lock`: many threads increment a shared counter using spinlocks.

---

# Building & Running

### **Makefile Updates**
Add new source files like:
```
barrier.o
uspin.o
```
Add test programs to the fs image.

### **Compile**
```
make
make qemu-nox
```

### **Run Tests**
Inside xv6:
```
t_waitpid
t_barrier
t_threads
t_lock
```

---

# Debugging Tips
- Use `cprintf` in the kernel, `printf` in user tests.
- Deadlocks in barrier: verify locking & wakeup channels.
- Thread issues: check stack sizes, alignment, and shared-memory correctness.
- `waitpid`: validate parent–child relationships and zombie handling.

---
# AI usage
- AI was used to format this README, and for better debugging of logic, main logic was written by us.
---

**End of README**
