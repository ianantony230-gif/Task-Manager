# Task-Manager
class Task:
    def __init__(self, title, deadline, priority):
        self.title = title
        self.deadline = deadline
        self.priority = priority
        self.completed = False

    def complete(self):
        self.completed = True


tasks = []

def add_task():
    title = input("Task: ").strip()
    deadline = input("Deadline (YYYY-MM-DD): ").strip()
    priority = input("Priority (High/Medium/Low): ").strip()

    if not title:
        print("Task cannot be empty")
        return

    tasks.append(Task(title, deadline, priority))
    print("Task added")

def list_tasks():
    if not tasks:
        print("No tasks available")
        return

    print("\nTasks:")
    print("-" * 50)

    for index, task in enumerate(tasks, start=1):
        status = "Done" if task.completed else "Pending"
        print(f"{index}. {task.title} | {task.deadline} | {task.priority} | {status}")

def mark_complete():
    list_tasks()

    if not tasks:
        return

    try:
        choice = int(input("Select task number: "))
        tasks[choice - 1].complete()
        print("Task marked as complete")
    except (ValueError, IndexError):
        print("Invalid selection")

def main():
    while True:
        print("\n1. Add Task")
        print("2. View Tasks")
        print("3. Complete Task")
        print("4. Exit")

        choice = input("Select: ").strip()

        if choice == "1":
            add_task()
        elif choice == "2":
            list_tasks()
        elif choice == "3":
            mark_complete()
        elif choice == "4":
            break
        else:
            print("Invalid option")

if __name__ == "__main__":
    main()
