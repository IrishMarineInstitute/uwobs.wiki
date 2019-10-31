## Problems
 * Most of the streaming and archiving problems we've seen are related to the aja;
    * (Paul to Document)
 * Files not appearing in the archive?
    * Are the files being written to storage on spidvid server?
      * ```dmuser@spidvid:~$ ls /mnt/video/aja-helo-1H000314```
    * Is the rsync job running OK on dmdmznexstor01?
      ```
      opsuser@dmdmznexstor01:~$ tail logs/rsync-video.log
      total size is 0  speedup is 0.00
      Thu Oct 31 10:12:01 GMT 2019
      receiving incremental file list
      
      sent 658 bytes  received 13,298 bytes  27,912.00 bytes/sec
      total size is 0  speedup is 0.00
      receiving incremental file list
      
      sent 80 bytes  received 1,004 bytes  2,168.00 bytes/sec
      total size is 0  speedup is 0.00```
      ```
    * What else?