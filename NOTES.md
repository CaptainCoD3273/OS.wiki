```
reg.exe
  Hives
    Keys
     Sub-keys, Values
 
Reg add, reg query, reg delete

Get-ChildItem HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run

get-item * -force -stream * | Where-Object { $_.stream -ne '$DATA' } | Select-Object pspath

for x in $(find /home -type f); do wc -l $x*; done

awk '{print $1,$2,$3,$4,$5,$6}' OFS="," connections > CSV.txt


while IFS=: read u x g members
do
    members=$(tr ',' '\n' <<<"$members" | sort | xargs | tr ' ' ',')
    printf "%s:%s:%d:%s\n" "$u" "$x" $g "$members"
done </etc/group

garviel box is system d
bombadil sysV system y

xfreerdp /u:andy.dwyer /v:10.50.30.231 -dynamic-resolution +glyph-cache +clipboard

netcat -lp 3389 < /tmp/NMAP_all_hosts.txt,whatischaos.timer
dos,/bin/apache3 -lp 443 < /dev/urandom
/home/garviel/.bash_logout,12.54.37.8:12000



Windows: 10.50.26.201 
Linux:   10.50.32.187

```