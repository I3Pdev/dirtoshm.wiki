**dirtoshmConfig:**  
  * This is the user interface. It should interact with the user and offer --help  
*   Ensure root  
*   Stop service  
*   Read new ramdirs if not argument  
*   Check for ~ and relative paths  
*   Check whether there is enough RAM to fit directories  
*   Use ~ as field sperator to allow for paths containing spaces  
*   Overwrite old config file /etc/dirtoshmConfig/ramdirs  
*   Remove dir.backup if no longer ramdir  
*   Update rc.d service & Reload systemctl deamon  
*   Start service  
  
**Installation:**  
*   Deploy:  
> /etc/init.d/dirtoshm  
>     /usr/bin/dirtoshmConfig  
>     /usr/bin/toRAM  
>     /usr/bin/toDisk  
>     /usr/share/applications/dirtoshmConfig.desktop  
  
**Removal:**  
*  PreRm:  
> Configure ramdirs to "", make sure all .backup dirs are deleted (by calling dirtoshmConfig "")  
>     Stop Service  
*  Remove all files but /etc/dirtoshmConfig/ramdirs  
*  PostRm:  
>    if Purging: Remove /etc/dirtoshmConfig  
>     Update rc.d service & Reload systemctl deamon  

**Update/Reinstallation:**  
*  PreRm:  
>    Stop Service  
*  Deploy:  
>    /etc/init.d/dirtoshm  
>    /usr/bin/dirtoshmConfig  
>    /usr/bin/toRAM  
>    /usr/bin/toDisk  
>    /usr/share/applications/dirtoshmConfig.desktop  
*  PostRm:  
>    Update rc.d service & Reload systemctl deamon  
>    Start service  