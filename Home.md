<h2>Main-Task</h2>

<p>
For multi-tasking the main-task has to wait in a dispatched-loop.<br />

> [!IMPORTANT]
> Sleeping and waiting for signals is not allowed in dispatched handlers and will throw an exception.
</p>

```cpp
VOID Main()
{
// Your code
DispatchedQueue::Enter();
}

DispatchedQueue::Append(OnComplete); // Procedure
DispatchedQueue::Append(this, &Example::OnComplete); // Member-procedure
DispatchedQueue::Append(this, [this, param](){ OnComplete(param); } // Member-function
DispatchedQueue::Append(nullptr, [param](){ OnComplete(param); } // Static function
```
<br />

<h2>Task-Creation</h2>

<p>
You can create a task with a procedure, a member-procedure or a lambda.<br />
Service-tasks have high priority and are not suspended by the scheduler.
</p>
<br />

> [!NOTE]
> The new task is not run immediately, You can decide what to do when the task is done.
<br />

```cpp
Task::Create(DoTask); // Static procedure
Task::Create(this, &Application::DoTask); // Member-procedure
Task::Create(this, [this, param](){ DoTask(param); }); // Member-function
Task::Create(nullptr, [param](){ DoTask(param); }); // Static function

auto task=Task::Create(DoTask, "my_task", 2048); // Task-name and stack-size
task->Then(this, [this, task]() // Dispatched to main-task
    {
    if(StatusHelper::Failed(task->GetStatus())
        return;
    auto result=task->Result.As<String>();
    Console::Print(result);
    });
```
<br />

<h2>Critical Section</h2>

<p>
The CriticalSection keeps other cores in a spin-loop when held by a SpinLock.<br />

> [!IMPORTANT]
> Interrupts are kept disabled, You should only use it in interrupt-handlers and service-tasks.<br />

<br />
<img src="https://github.com/user-attachments/assets/659ce983-5e1b-4731-bdf0-f664e43b44b5" width="500" /><br />
</p>
<br />

<h2>Mutex</h2>

<p>
The Mutex causes other tasks to be suspended. There are different locks for different use-cases.<br />
For read-only operations You can use a ReadLock, the WriteLock gives You exclusive access.<br />

> [!NOTE]
> You can't use a Mutex in an ISR and only hold one ReadLock at a time.
<br />
<img src="https://github.com/user-attachments/assets/a5e7dd3b-1984-457e-a2ea-76c40ca5b676" width="800" /><br />
</p>
<br /><br />

<h2>Dynamic Prioritization</h2>

<p>
You can raise the priority of a task on a function-level with a CriticalMutex.<br />
The scheduler keeps Your task running for the time holding the lock.<br />
</p>

<img src="https://github.com/user-attachments/assets/71e6756f-f9c9-4639-bf95-48fc9099e7f5" width="1000" /><br />

<p>
I've designed it especially for the <a href="https://github.com/svenbieg/Heap">Heap</a>,
but You should use it for every resource shared with a service-task.<br />
<br />

> [!IMPORTANT]
> A user-task could be suspended and block a service-task.

</p>
<br />

<h2>Signal</h2>

<p>
The Signal is used to synchronize tasks. You can wait for a Signal until multiple tasks or an interrupt-handler trigger it.<br />
<br />
<img src="https://github.com/user-attachments/assets/5b64d63f-5b5c-47f7-ab47-a5cd4ad1f555" width="500" />
<br />
<br />

<h2>Example</h2>

<p>
Here is an example how You can store data from a device on the heap:<br />
</p>

```cpp
VOID Device::HandleInterrupt()
{
// Your code
SpinLock lock(m_CriticalSection);
SIZE_T written=m_RingBuffer.Append(...);
if(written<available)
    m_Status=Status::BufferOverrun;
m_Signal.Trigger();
}

VOID Device::ServiceTask()
{
auto task=Task::Get();
SpinLock lock(m_CriticalSection);
while(!task->Cancelled)
    {
    if(StatusHelper::Failed(m_Status))
        throw DeviceNotReadyException();
    SIZE_T available=m_RingBuffer.Available();
    if(!available)
        {
        m_Signal.Wait(lock); // Unlocked while waiting
        continue;
        }
    lock.Unlock(); // Unlocked while on the heap
    auto data=Buffer::Create(available);
    lock.Lock(); // Locked while consuming
    m_RingBuffer.Consume(data->Begin(), available);
    lock.Unlock(); // Unlocked while dispatching
    DispatchedQueue::Append(this, [this, data](){ DataReceived(this, data); }); // Event on main-task
    lock.Lock(); // Locked in next loop
    }
}
```

</p>
<br />