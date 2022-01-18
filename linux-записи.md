
**Kitty Putty**

Бывает так, что сессия ограничена по времени 

```
[root@stgp-etl chabanau_am]# cat /etc/ssh/sshd_config |grep -v -E "^#|^$"| grep ClientAliveInterval
ClientAliveInterval 300
```

тут 5 минут и выкидывает, это хорошо, но плохо тем, что постоянно надо логинться вновь, в конечном счете 
руки сами уже будут набирать автоматически пароль, но можно сделать иначе.


