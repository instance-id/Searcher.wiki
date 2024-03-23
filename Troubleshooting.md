
<table>
<tr>
<th>Issue</th><th>Cause</th><th>Resolution</th>
</tr>
<tr>

<td>

Windows:
`sqlite3.OperationalError: no such table: settings`<br> 

```shell 
Traceback (most recent call last):
  File "C:\PROGRA~1/SIDEEF~1/HOUDIN~1.653/houdini/python3.10libs\hdefereval.py", line 155, in _processDeferred
    result = code(*args, **kwargs)
  File "C:\Users/<your_user>/software/Searcher_0.1.4/Searcher/python3.10libs\searcher\searchersetup.py", line 285, in dbupdate
    chindex = getchangeindex(cur)
  File "C:\Users/<your_user>/software/Searcher_0.1.4/Searcher/python3.10libs\searcher\searchersetup.py", line 212, in getchangeindex
    cur.execute("SELECT indexvalue FROM settings")
sqlite3.OperationalError: no such table: settings
```

</td>

<td>
If you open Houdini but don't yet have the correct sqlite.dll in place (with FTS - Full-Text Search enabled) the database that searcher attempts to create is not correct due to Houdini having errored out early on in the setup process.
</td>

<td>

Ensure you have the correct sqlite.dll installed in<br>
` C:\Program Files\Side Effects Software\Houdini xx.x.xxx\bin ` (see README.md) <br><br>
Navigate to the following location and locate the file ` searcher.db ` and delete it:<br>

```powershell
C:\\Users\\<your_user>\\Documents\\houdini20.0\\Searcher
```
Once you have the correct sqlite.dll in place, reopen Houdini. It will recreate searchers internal database, and you should be good to go.
</td>

</tr>
</table>

