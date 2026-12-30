# Task 2: Create a shared team folder

Only the devteam should be able to open the /srv/project folder

## Commands
```bash
sudo mkdir -p /srv/project
sudo chown root:devteam /srv/project
sudo chmod 2770 /srv/project
ls -ld /srv/project
```

## Screenshot

![image](screenshots/Task%202:%20Create%20a%20shared%20team%20folder.png)