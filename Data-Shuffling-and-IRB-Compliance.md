# Brain Wave Data Handling

Data generated from the BCI device is considered a donation and falls under purview of the IRB. For privacy reasons, we randomize the file names and creation time stamps of the brain wave files, so the data cannot be linked to the person from whom it was donated. 

## Script Details 

This code is located in the folder `scripts`

### Sorting and Renaming
The script is named paired_file_shuffler.sh, and is a patch from initial work by Henry Marty. The script requires two inputs 
`path to left directory` and `path to right directory` These arguments must be passed in order, because the script renames the files in the first argument `Left<Random Number N>` and the second argument `Right<Random Number N>`   

Both the left and right directories must have an equal number of files, or the script will assume there is unpaired data and exit with an error message. 
The script sorts each directory alphanumerically before randomly assigning a new filename. It has no way of knowing the correct pair-mate for each file, so it requires the data in each directory is already named to match its pair in the other directory. 

The first alphanumeric filename in the `Left` directory needs to be the Left-Hand Pair for the first alphanumeric filename in the `Right` directory which is the corresponding Right-Hand Pair file. And this must be true for all paired files in the Left and Right directories. 

As an example in the screenshot below, all `Number` files in the `Left` directory pair with the alphabetical ordering of the `Letter` files in the `Right` directory, and the filenames for the Left/Right pairs correctly sort in order. 

 
![Paired_Directory_Example](https://user-images.githubusercontent.com/71792574/221229957-9ef191a3-d518-4f1f-8cb2-13dd2ba8b2a0.png)
### Time Stamp

Each file is given a random file creation date, so that data donations can't be linked to individual donation dates. The script selects a random date within the last ten days, stops the automatic time syncing from the OS, calls the name randomizing script which generates a random name and creation date, and then resumes the time syncing. 

There are two sets of time syncing controls in the script. Debian uses `timedatectl` and cron commands. RHEL uses `systemctl` and cronyd

If you are using a different distro, this article may help you find the appropriate commands: 
https://www.cyberciti.biz/faq/restarting-ntp-service-on-linux/

## Script Operation Instructions 
   
   ### Single Command 

RUN:  

       <path>paired_file_shuffler.sh <path to left data> <path to right data>  
E.G.:  

       ./paired_file_shuffler.sh data/left data/right 
       

## Script Automation: 

The script can be configured to run automatically. Our projects desired settings are to choose between running weekly or every 30 seconds. In both cases, you edit using crontab. 

In terminal RUN:        
    
    sudo crontab -e 

   ### Weekly Automation 



Append to the bottom of the cron file:  
 
      0 0 * * 0 <path to paired_file_shuffler.sh> <path_to left_data> <path_to_right_data> 

### Run Every 30 Seconds 

Append to the bottom of the cron file:  

      * * * * * <path to paired_file_shuffler.sh> <path_to left_data> <path_to_right_data> 
      * * * * * sleep 30; <path to paired_file_shuffler.sh> <path_to left_data> <path_to_right_data> 



 ## Examples
 This shows how to enter the command for a single use. Entering the script to run in crontab will function similarly. Highlighted in white shows the command entered from a terminal in the location of the script. The `left` and `right` directories to be randomized are located inside the subdirecctory `data_test` 

![single_run_command](https://user-images.githubusercontent.com/71792574/221260267-8b4c1102-b48d-4337-90ee-fa8f3cde0a32.png)




 This bottom of this image shows the crontab log, opened with `crontab -l` set to run every 30 seconds. Replace these two commands or add the weekly command to implement a weekly shuffle. Editing of crontab is done with `crontab -e` 

         
![crontab example](https://user-images.githubusercontent.com/71792574/221225053-26a143db-695e-4c44-9c64-feeed3f3a218.png)