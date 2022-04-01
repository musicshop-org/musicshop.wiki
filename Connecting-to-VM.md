Windows:
1. navigate to `C:\users\%username%\.ssh`
2. create the .ssh folder if it doesn't already exist
3. create `config` file:
```
Host fhv1
  AddKeysToAgent yes
  HostName 10.0.40.162
  User fhv_team
  IdentityFile ~/.ssh/fhv_team.2.key

Host fhv2
  AddKeysToAgent yes
  HostName 10.0.40.163
  User fhv_team
  IdentityFile ~/.ssh/fhv_team.2.key
```

4. copy the fhv.team.2.key file into the .ssh folder
5. start powershell
6. `ssh fhv1` to connect to server 1 and `ssh fhv2` to connect to server 2
