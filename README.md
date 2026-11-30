# Philosophers 42

> Implementation of the classic **Dining Philosophers Problem** using threads and synchronization.  
> A project from the 42 curriculum that explores concurrency, deadlocks, and resource management.

---

## 🧵 About the Project
The Dining Philosophers problem is a classic concurrency challenge:  
- Philosophers sit around a table with a fork between each of them.  
- To eat, a philosopher needs **two forks**.  
- Philosophers alternate between **thinking**, **eating**, and **sleeping**.  
- The program must avoid **deadlocks** and **race conditions** while ensuring no philosopher starves.

This project demonstrates:
- Thread creation and management  
- Synchronization with mutexes  
- Avoiding deadlocks and starvation  
- Clean resource allocation and freeing  

---

### Installation
```bash
# Clone the repository
git clone git@github.com:yel-alja/philosophers.git

# Navigate into the project
cd philosophers/philo

# Compilation
make

#test
./philo 5 800 200 200 
