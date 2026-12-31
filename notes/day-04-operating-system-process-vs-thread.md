# Day 04 — Operating System: Process vs Thread

## Simple Hinglish mein samjho

Jab hum phone ya computer par koi app kholte hain, to woh app chalne ke liye memory mein load hota hai. Chalte hue program ko hi **Process** kehte hain.

Example: WhatsApp khola = ek process chalu ho gaya.

Ab usi app ke andar ek saath kai kaam hote hain — message bhejna, photo download hona, notification aana. App ke andar ke in chhote-chhote kaamon ko **Thread** kehte hain.

Ek line mein yaad rakho:

> **Process = poora app (chalta hua program)**
> **Thread = us app ke andar ka ek chhota kaam**

## Exam ke liye English points

- A **process** is a program in execution. It has its own memory space, code, data and resources.
- A **thread** is the smallest unit of execution inside a process. Multiple threads of the same process share the same memory and resources.
- Creating a thread is faster and cheaper than creating a new process, because threads share memory.
- If one process crashes, other processes are usually not affected. But if one thread crashes, it can affect the whole process.
- Example: In a web browser, each tab can run as a separate process, while downloading a file and showing the page can be separate threads inside it.

## Difference table (exam mein seedha likhne ke liye)

| Point | Process | Thread |
|---|---|---|
| Meaning | Program in execution | Smallest part of a process |
| Memory | Separate memory for each process | Threads share the process memory |
| Creation time | More time | Less time |
| Communication | Difficult (needs IPC) | Easy (shared memory) |
| Crash effect | Other processes stay safe | Whole process may crash |

## Ek real-life example

Ek restaurant socho:

- **Process** = poora restaurant
- **Threads** = uske andar kaam karne wale waiter, cook aur cashier

Sab ek hi jagah (memory) share karte hain, lekin har ek ka kaam alag hai.

## Aaj ka revision sawal

Agar ek app hang ho jaye lekin baaki apps chalte rahein, to ye process ka fayda hai ya thread ka? Jawab: process ka — kyunki har process ki memory alag hoti hai.
