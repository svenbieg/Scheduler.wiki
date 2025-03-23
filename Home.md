<h2>Main-Task</h2>

<p>
For multi-tasking the main-task has to wait in a dispatched-loop.<br />

> [!IMPORTANT]
> Sleeping and waiting for signals is not allowed in dispatched handlers and will throw an exception.
</p>

```cpp
INT Main()
{
// Your code
DispatchedQueue::Enter();
return 0;
}

DispatchedQueue::Append(OnComplete); // Procedure
DispatchedQueue::Append(this, &Example::OnComplete); // Member-procedure
DispatchedQueue::Append(this, [this, param](){ OnComplete(param); } // Member-function
DispatchedQueue::Append(nullptr, [param](){ OnComplete(param); } // Static function
```
<br />

<h2>Task-Creation</h2>

<p>
You can create a task with a procedure, a member-procedure or a lambda.

> [!NOTE]
> The new task is not run immediately, You can decide what to do when the task is done.
</p>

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
It has a DataSyncBarrier on entry, and a DataStoreBarrier on exit.<br />

> [!IMPORTANT]
> Interrupts are kept disabled. You should only use it for simple operations like short linked lists.<br />

<br />
<img src="https://github.com/user-attachments/assets/2998f74b-ae62-4ae1-b451-eab04d56edfb" width="600" />
</p>
<br /><br />

<h2>Mutex</h2>

<p>
The Mutex causes other tasks to be suspended. There are different locks for different use-cases.<br />
For read-only operations You can use a ReadLock, the WriteLock gives You exclusive access.<br />

> [!NOTE]
> You can't use a Mutex in an interrupt-service-routine, but a CriticalSection.
<br />
<img src="https://github.com/user-attachments/assets/99416e4b-202c-4025-8b3f-bac292c0644b" width="1000" /><br />
</p>
<br />

<h2>Dynamic Prioritization</h2>

<p>
You can raise the priority of a task on a function-level with a TaskLock.<br />
The scheduler prepends Your locked task and keeps it running.<br />
</p>

<p>
I've designed it especially for the <a href="https://github.com/svenbieg/Heap">heap</a>,
but You can use it for every short operation and service-tasks.<br />
<br />

<img src="https://github.com/user-attachments/assets/31db6298-c985-4d3f-bbf0-87f6f80c6aa5" width="83%" />
</p>

<p>
An unlocked task would cause some extra task-switches.<br />
<br />
<img src="https://github.com/user-attachments/assets/6fba3824-a858-4785-bc35-8ebea0f78208" width="100%" /><br />
</p>
<br />

<h2>Signal</h2>

<p>
The Signal is used to synchronize tasks. You can wait for a Signal until another task or an interrupt service routine triggers it.<br />
<br />
<img src="https://github.com/user-attachments/assets/5b64d63f-5b5c-47f7-ab47-a5cd4ad1f555" width="600" />
<br />
<br />
Here is an example how to store data from a device on the heap:<br />

```cpp
VOID Device::HandleInterrupt()
{
// Your code
SpinLock lock(m_CriticalSection);
SIZE_T written=m_RingBuffer.Append(...); // Buffer-overrun?
m_Signal.Trigger(written==available? Status::Success: Status::BufferOverrun); // Cancelled
}

VOID Device::ServiceTask()
{
auto task=Task::Get();
task->Lock(); // Raising priority
SpinLock lock(m_CriticalSection);
while(!task->Cancelled)
    {
    SIZE_T available=m_RingBuffer.Available();
    if(!available)
        {
        m_Signal.Wait(lock); // Unlocked while waiting
        available=m_RingBuffer.Available();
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