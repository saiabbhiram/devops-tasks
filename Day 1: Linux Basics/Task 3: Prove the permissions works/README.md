# Task 3: Prove the permissions work

dev writes a file and tester reads it. A guest outside the team must be blocked.

## Commands
```bash
sudo su - dev -c "echo 'hello from dev' > /srv/project/notes.txt"
sudo su - tester -c "cat /srv/project/notes.txt"
sudo useradd -m guest1
sudo su - guest1 -c "ls /srv/project"
```

## Screenshots

![Image](screenshots/Task%203:%20Prove%20the%20permissions%20work.png)