# Task 1: Create a team and two users

A group gives the same access to many people at once. -m creates a home folder, -aG adds the user to a group

```bash

sudo groupadd devteam
sudo useradd -m -s /bin/bash dev
sudo useradd -m -s /bin/bash tester
sudo usermod -aG devteam dev
sudo usermod -aG devteam tester
id dev
id tester

```
## Screenshots

![Image](screenshots/Task%201:%20Create%20a%20team%20and%20two%20users.png)