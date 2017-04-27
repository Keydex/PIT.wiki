Monday Night -> Check in for functionality
Buglist -> Interesting bugs, and how to solve them


#Multiple Terminal
- Easier to implement, implement this first.
- Need to implement three terminals, T1, T2, T3, each with a root shell independent of each other.
- They will test edge cases, they all have their own keyboard, and own video memory buffer. So have separate keyboard buffers.
-> Careful with fish, as it maps directly into video memory. i.e. if Terminal 3 is still executing fish and you switch to terminal 2, fish will write in terminal 2's video memory. (Suggestion: Store a global buffer, uint8_t key_buff[3], this will hold the keyboard buffer, and each terminal will have a copy of it.

ALT+F1 will switch to T1

#Scheduler
- Multi_term handles only the keyboard and video.
- For scheduler we handle all the context switch.

`RoundRobin` Means scheduler jumps between multiple terminals. Terminals is nothing but display, scheduler is the back end. You don't context switch when you switch terminal, only scheduler for this reason. (Ask anthony if this doesn't make sense).

Problems. If scheduler is in context of terminal one, but your display/terminal is on terminal two and you press a key, make sure your terminal only writes to terminal two's buffer. 

Use PIT, not RTC for scheduler. PIT is CPU based timer so it's very reliable. It's a function in our IDT table, we will see a PIT interrupt. In the handler we want to call a function called `schd();` and `putc();` ??(I don't understand the putc part, he erased it). This calls schd regularly which will go to the next terminal and context switch. They will test this with fish. 

#To test scheduler.
- Run counter in Terminal 3, switch to terminal two. Wait five seconds, go back to terminal 3, terminal three should have printed counter already. If it starts from 0/small value then our scheduler isn't working. 

#PIT
-sched(), when it gets called it's already in kernel space, when it returns it's still in kernel space because you haven't returned back
- user->kernel is handled by interrupt handler??
- iret kernel -> user

#Scheduler State
- When sched gets called, it'll save the current state, and load the next state, then do a context switch.
- In kernel space, save esp, ebp, eflags, general register,  tss, paging. Don't need EIP
- Load next state, ESP, EBP, TSS, eflags, general register,  Paging
- ?? Unsure about this, EIP points before context switcH?

To make sure only one program in the terminal executes, you can make a task struct, or restore esp/ebp in PCB?
