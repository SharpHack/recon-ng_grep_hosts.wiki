grep links from the html report:

grep "<td>" att_com.html | cut -d ">" -f 3 | cut -d "<" -f 1 | wc -l
Welcome to the recon-ng_grep_hosts wiki!
